"""Generate an animated profile card from public GitHub REST API data."""

import argparse
import json
import math
import os
import re
import sys
import time
from collections import Counter
from dataclasses import dataclass
from datetime import date, datetime, time as midnight_time, timedelta, timezone
from email.utils import parsedate_to_datetime
from pathlib import Path
from tempfile import NamedTemporaryFile
from urllib.error import HTTPError, URLError
from urllib.parse import quote, urlencode, urlsplit
from urllib.request import Request, urlopen
from xml.etree import ElementTree
from xml.sax.saxutils import escape

USERNAME = "iY0MEE"
PROFILE_REPO = f"{USERNAME}/{USERNAME}".casefold()
OUTPUT = Path(__file__).resolve().parents[1] / "stats.svg"
API = "https://api.github.com"
UTC = timezone.utc
DAY = timedelta(days=1)
SECOND = timedelta(seconds=1)
COUNT_STEPS = 10
COUNT_ROW_HEIGHT = 28


class GitHubError(RuntimeError):
    def __init__(self, status, path, detail):
        self.status = status
        self.detail = detail
        super().__init__(f"GitHub HTTP {status} for {path} ({detail})")


def retry_delay(status, headers, detail, retries):
    retry_after = headers.get("Retry-After")
    remaining = headers.get("X-RateLimit-Remaining")
    rate_limited = status in (403, 429) and (
        status == 429 or remaining == "0" or retry_after
        or "rate limit" in detail.lower() or "abuse detection" in detail.lower()
    )
    if not rate_limited and status not in (500, 502, 503, 504):
        return None

    delays = []
    if retry_after:
        try:
            if retry_after.isdecimal():
                delays.append(int(retry_after))
            else:
                retry_at = parsedate_to_datetime(retry_after).replace(tzinfo=UTC)
                delays.append(math.ceil(retry_at.timestamp() - time.time()))
        except (TypeError, ValueError, OverflowError):
            pass
    reset = headers.get("X-RateLimit-Reset", "")
    if rate_limited and remaining == "0" and reset.isdecimal():
        delays.append(math.ceil(int(reset) - time.time()) + 1)
    default_delay = (60 if rate_limited else 1) * 2 ** retries
    return max(1, max(delays, default=default_delay))


class GitHub:
    def __init__(self, token):
        self.token = token
        self.wait_budget = 120

    def get(self, path):
        return self._request(API + path)[0]

    def items(self, path, **params):
        query = urlencode({**params, "per_page": 100})
        url = f"{API}{path}?{query}"
        while url:
            data, link = self._request(url)
            yield from data
            next_page = re.search(r'<([^>]+)>\s*;\s*rel="next"', link)
            url = next_page.group(1) if next_page else None

    def _request(self, url):
        destination = urlsplit(url)
        if (destination.scheme, destination.netloc) != ("https", "api.github.com"):
            raise RuntimeError(f"Unexpected GitHub pagination URL {url}")

        token = self.token
        retries = 0
        while True:
            request = Request(url, headers={
                "Accept": "application/vnd.github+json",
                "User-Agent": "iY0MEE-profile-stats",
                "X-GitHub-Api-Version": "2022-11-28",
            })
            if token:
                request.add_unredirected_header("Authorization", f"Bearer {token}")
            try:
                with urlopen(request, timeout=20) as response:
                    return json.load(response), response.headers.get("Link", "")
            except HTTPError as error:
                with error:
                    try:
                        detail = str(json.load(error).get("message") or error.reason)
                    except (ValueError, AttributeError):
                        detail = str(error.reason)
                problem = GitHubError(error.code, destination.path, detail)
                delay = retry_delay(error.code, error.headers, detail, retries)
                if delay is None:
                    # An Actions token can be scoped to the profile repository.
                    # Every endpoint called here also serves public data anonymously.
                    if token and (error.code == 404 or
                                  (error.code == 403 and "not accessible" in detail.lower())):
                        token = None
                        continue
                    raise problem from None
            except (URLError, TimeoutError, ConnectionError) as error:
                problem = RuntimeError(f"GitHub request for {destination.path} failed ({error})")
                delay = 2 ** retries

            if retries >= 2 or delay > self.wait_budget:
                raise RuntimeError(f"{problem}. Retry budget exhausted.") from None
            print(f"{problem}. Retrying in {delay}s.", file=sys.stderr, flush=True)
            time.sleep(delay)
            self.wait_budget -= delay
            retries += 1


@dataclass
class Stats:
    repositories: int
    followers: int
    stars: int
    year: int
    commits: int
    streak: int
    languages: list[tuple[str, float]]
    most_starred: tuple[str, int] | None
    latest_push: tuple[str, date] | None


def github_time(value):
    return datetime.fromisoformat(value.replace("Z", "+00:00")).astimezone(UTC)


def midnight(day):
    return datetime.combine(day, midnight_time.min, tzinfo=UTC)


def commits_in_window(api, repo_paths, start, end):
    # Filter exact boundaries locally as well, including midnight at the start.
    params = {
        "author": USERNAME,
        "since": (start - SECOND).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "until": (end + SECOND).strftime("%Y-%m-%dT%H:%M:%SZ"),
    }
    for path in repo_paths:
        try:
            # Without a sha parameter, GitHub walks the default branch.
            for item in api.items(path + "/commits", **params):
                committed = github_time(item["commit"]["committer"]["date"])
                if start <= committed <= end:
                    yield item["sha"], committed.date()
        except GitHubError as error:
            if error.status != 409 or "empty" not in error.detail.lower():
                raise


def activity(api, repo_paths, now):
    today = now.date()
    year_start = date(now.year, 1, 1)
    window_start = min(year_start, today - DAY)
    hashes = set()
    days = set()
    for sha, day in commits_in_window(api, repo_paths, midnight(window_start), now):
        if day >= year_start:
            hashes.add(sha)
        days.add(day)

    day = today if today in days else today - DAY
    streak = 0
    while day in days:
        streak += 1
        day -= DAY
        if day < window_start:
            end = midnight(window_start) - SECOND
            window_start -= timedelta(days=90)
            days = {
                commit_day
                for _, commit_day in commits_in_window(api, repo_paths, midnight(window_start), end)
            }
    return len(hashes), streak


def fetch_stats(api, now):
    user_path = f"/users/{quote(USERNAME, safe='')}"
    profile = api.get(user_path)
    repositories = [
        repo for repo in api.items(user_path + "/repos", type="owner", sort="full_name")
        if not repo["fork"] and not repo["private"]
    ]
    paths = [f"/repos/{quote(repo['full_name'], safe='/')}" for repo in repositories]

    language_bytes = Counter()
    for path in paths:
        language_bytes.update(api.get(path + "/languages"))
    total_bytes = sum(language_bytes.values())
    top_languages = sorted(language_bytes.items(), key=lambda pair: (-pair[1], pair[0]))[:5]
    languages = [(name, count * 100 / total_bytes) for name, count in top_languages if count > 0]

    most = min(repositories, key=lambda repo: (-repo["stargazers_count"], repo["name"]), default=None)
    # Ignore this card's scheduled pushes when choosing the most recently pushed repo.
    latest = max(
        (repo for repo in repositories if repo["pushed_at"] and repo["full_name"].casefold() != PROFILE_REPO),
        key=lambda repo: (github_time(repo["pushed_at"]), repo["name"]),
        default=None,
    )
    commits, streak = activity(api, paths, now)
    return Stats(
        repositories=len(repositories),
        followers=profile["followers"],
        stars=sum(repo["stargazers_count"] for repo in repositories),
        year=now.year,
        commits=commits,
        streak=streak,
        languages=languages,
        most_starred=(most["name"], most["stargazers_count"]) if most else None,
        latest_push=(latest["name"], github_time(latest["pushed_at"]).date()) if latest else None,
    )


def truncate(label, limit):
    return escape(label if len(label) <= limit else label[:limit - 1] + "…")


def count_up(label, value, x, y):
    font_size = min(22, 146 // len(f"{value:,}"))
    frames = []
    for step in range(COUNT_STEPS + 1):
        baseline = 19 + (step - COUNT_STEPS) * COUNT_ROW_HEIGHT
        number = value * step // COUNT_STEPS
        frames.append(f'<text x="0" y="{baseline}">{number:,}</text>')
    return f'''<text class="label" x="{x}" y="{y}">{escape(label)}</text>
  <svg x="{x}" y="{y + 6}" width="96" height="24" overflow="hidden" aria-hidden="true">
    <g class="count" font-size="{font_size}">{''.join(frames)}</g>
  </svg>'''


def percent_label(percent):
    return "<0.1%" if percent < 0.1 else f"{percent:.1f}%"


def language_rows(languages):
    colors = ("#2dd4bf", "#818cf8", "#f59e0b", "#38bdf8", "#c084fc")
    rows = []
    for index, (name, percent) in enumerate(languages):
        y = 89 + index * 19
        width = 235 * percent / 100
        rows.append(f'''<text class="label" x="242" y="{y}">{truncate(name, 25)}</text>
  <text class="label" x="477" y="{y}" text-anchor="end">{escape(percent_label(percent))}</text>
  <g transform="translate(242 {y + 5})">
    <rect width="235" height="4" rx="2" fill="#27313e"/>
    <rect class="bar" width="{width:.3f}" height="4" rx="2" fill="{colors[index]}"
          style="animation-delay:{0.12 * index:.2f}s"/>
  </g>''')
    return "\n  ".join(rows) or '<text class="label" x="242" y="92">No detected languages</text>'


def render_svg(stats):
    most, stars = stats.most_starred or ("—", 0)
    latest, pushed = stats.latest_push or ("—", None)
    star_label = f"{stars:,} {'star' if stars == 1 else 'stars'}" if stats.most_starred else ""
    streak = f"{stats.streak:,} {'day' if stats.streak == 1 else 'days'}"
    languages = ", ".join(f"{name} {percent_label(percent)}" for name, percent in stats.languages)
    language_summary = f"Top languages by share of all bytes are {languages}." if languages else "No languages detected."
    star_summary = f"The most-starred repo is {most} with {star_label}." if stats.most_starred else ""
    push_summary = f"The latest push outside the profile repo was to {latest} on {pushed}." if pushed else ""
    description = (
        f"{stats.repositories:,} public non-fork repos, {stats.followers:,} followers, "
        f"{stats.stars:,} stars, {stats.commits:,} authored commits in {stats.year}, "
        f"and a current streak of {streak}. Commits cover default branches and use UTC dates. "
        f"{language_summary} {star_summary} {push_summary}"
    ).rstrip()
    return f'''<svg xmlns="http://www.w3.org/2000/svg" width="495" height="240" viewBox="0 0 495 240"
     role="img" aria-labelledby="title detail">
  <title id="title">GitHub activity for {USERNAME}</title>
  <desc id="detail">{escape(description)}</desc>
  <style>
    text {{ font-family: ui-monospace, SFMono-Regular, Consolas, "Liberation Mono", monospace; }}
    .label {{ fill: #a5b1c2; font-size: 11px; }}
    .count {{ fill: #f0f6fc; font-weight: 700; animation: count 1s steps({COUNT_STEPS}, end); }}
    .bar {{ transform-origin: 0 0; animation: grow 1s cubic-bezier(.22,.75,.2,1) backwards; }}
    .cursor {{ animation: blink 1s step-end 4; }}
    .sweep {{ animation: sweep 3.2s ease-in-out; }}
    @keyframes count {{ from {{ transform: translateY({COUNT_ROW_HEIGHT * COUNT_STEPS}px); }} to {{ transform: translateY(0); }} }}
    @keyframes grow {{ from {{ transform: scaleX(0); }} to {{ transform: scaleX(1); }} }}
    @keyframes blink {{ 50% {{ opacity: 0; }} }}
    @keyframes sweep {{ from {{ transform: translateX(0); }} to {{ transform: translateX(660px); }} }}
    @media (prefers-reduced-motion: reduce) {{
      .count, .bar, .cursor, .sweep {{ animation: none; }}
    }}
  </style>
  <defs>
    <linearGradient id="shine">
      <stop stop-color="#2dd4bf" stop-opacity="0"/>
      <stop offset=".4" stop-color="#2dd4bf" stop-opacity=".9"/>
      <stop offset=".65" stop-color="#818cf8"/>
      <stop offset="1" stop-color="#818cf8" stop-opacity="0"/>
    </linearGradient>
    <mask id="border" maskUnits="userSpaceOnUse" x="0" y="0" width="495" height="240">
      <rect x=".5" y=".5" width="494" height="239" rx="14" fill="none" stroke="#fff"/>
    </mask>
  </defs>
  <rect x=".5" y=".5" width="494" height="239" rx="14" fill="#0d1117" stroke="#30363d"/>
  <g mask="url(#border)">
    <rect class="sweep" x="-165" width="165" height="240" fill="url(#shine)"/>
  </g>
  <path d="M18 48.5H477 M18 154.5H208 M224.5 61V178 M18 189.5H477" fill="none" stroke="#27313e"/>

  <text x="18" y="32" fill="#f0f6fc" font-size="19" font-weight="700">{USERNAME}</text>
  <rect class="cursor" x="91" y="20" width="7" height="13" rx="1.5" fill="#2dd4bf"/>
  <text class="label" x="477" y="31" text-anchor="end">GITHUB ACTIVITY · UTC</text>

  {count_up("Public repos", stats.repositories, 18, 69)}
  {count_up("Followers", stats.followers, 120, 69)}
  {count_up("Total stars", stats.stars, 18, 117)}
  {count_up(f"{stats.year} commits", stats.commits, 120, 117)}
  <text class="label" x="18" y="175">Current streak</text>
  <text x="208" y="175" fill="#2dd4bf" font-size="12" text-anchor="end">{streak}</text>

  <text x="242" y="69" fill="#f0f6fc" font-size="12" font-weight="700">Top languages</text>
  <text class="label" x="477" y="69" text-anchor="end">BY BYTES</text>
  {language_rows(stats.languages)}

  <text class="label" x="18" y="208">Most-starred</text>
  <text x="116" y="208" fill="#f0f6fc" font-size="11">{truncate(most, 37)}</text>
  <text x="477" y="208" fill="#f59e0b" font-size="11" text-anchor="end">{star_label}</text>
  <text class="label" x="18" y="226">Latest push</text>
  <text x="116" y="226" fill="#f0f6fc" font-size="11">{truncate(latest, 37)}</text>
  <text class="label" x="477" y="226" text-anchor="end">{pushed or ''}</text>
</svg>
'''


def write_svg(path, svg):
    if len(svg) >= 100_000:
        raise ValueError("The SVG must be smaller than 100 KB")
    ElementTree.fromstring(svg)
    if path.exists() and path.read_bytes() == svg:
        return False

    temporary = NamedTemporaryFile(dir=path.parent, prefix=".stats-", delete=False)
    scratch = Path(temporary.name)
    try:
        with temporary:
            temporary.write(svg)
        scratch.replace(path)
    finally:
        scratch.unlink(missing_ok=True)
    return True


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--output", type=Path, default=OUTPUT, help="SVG path (default: stats.svg in the repo root)")
    args = parser.parse_args()
    try:
        now = datetime.now(UTC).replace(microsecond=0)
        stats = fetch_stats(GitHub(os.environ.get("GITHUB_TOKEN")), now)
        svg = render_svg(stats).encode("utf-8")
        changed = write_svg(args.output, svg)
    except (OSError, RuntimeError, ValueError, ElementTree.ParseError) as error:
        sys.exit(str(error))
    outcome = "Updated" if changed else "Unchanged"
    print(f"{outcome} {args.output} ({len(svg):,} bytes)")


if __name__ == "__main__":
    main()

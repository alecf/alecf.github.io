# alecf.github.io

Alec's homepage: side projects first, then a topographic map of his career.

The homepage is hand-written HTML in `index.html`. Screenshots live in `projects/<project-id>/`. GitHub Pages builds the site with Jekyll, which adds the log (`/log/`) and its Atom feed (`/log/feed.xml`) and fills in the homepage's Log section. Open the built site, not the raw file: `index.html` now has front matter and a few Liquid tags. Because Jekyll runs the whole page through Liquid, any literal `{{` or `{%` you add (in project copy, a code sample or the script) must be wrapped in `{% raw %}…{% endraw %}`, or the Pages build fails and the site stops updating.

## Adding a project

1. Copy one of the `<article class="proj">` blocks in `index.html` and paste it where you want it in the list (order on the page is the order in the file).
2. Give it a new `id`. That's its shareable link: `alecf.com/#your-id`.
3. Write whatever HTML you like inside it. A few things get picked up automatically:
   - the `<h3>` is the project's name on the map
   - the first plain `<p>` becomes its note on the map
   - links inside `<p class="links">` show up on the map too
4. Optional `data-*` attributes on the `<article>`:

   | attribute | what it does |
   |---|---|
   | `data-status` | `open` (Live), `rough` (Early), `building` (In progress), or `idea` (Idea) |
   | `data-started` | `YYYY-MM-DD`. Puts its peak on the map beside that stretch of the career. Peaks updated in the last 30 days (`data-updated`) get a flag |
   | `data-updated` | `YYYY-MM-DD`, the last real commit (not bots or dependency bumps) |
   | `data-commits` | sets how tall its peak is on the map |
   | `data-repo` | `owner/name` on GitHub |
   | `data-release` | latest release tag, e.g. `v1.2.3`. Shows as "latest release 1.2.3", linked to the GitHub release page |
   | `data-released` | `YYYY-MM-DD` the release was published |
   | `data-short` | a shorter name for the elevation profile |

5. Drop screenshots in `projects/<id>/` and reference them with `<figure>`. Two images side by side: `<figure class="shots">`. Pixel art: add `class="pixels"` to the `<img>`.

## Writing a log post

1. Write it in Markdown in `_drafts/<slug>.md`, with a `title:` and a one-line `description:` in the front matter. Drafts are never published.
2. To publish, move it to `_posts/YYYY-MM-DD-<slug>.md`. It goes live at `alecf.com/log/YYYY/<slug>/`, shows up in the feed, and the three newest posts appear in the homepage's Log section.
3. Preview locally with `jekyll serve --drafts` (needs `gem install jekyll -v '~> 3.10' jekyll-feed kramdown-parser-gfm webrick`).

Until the first post is in `_posts/`, the homepage hides the Log section, the Log nav link and the RSS footer link.

## Other content

Career stops, interests and footer links are near the top of the `<script>` in `index.html`.

## Custom domain

The site is served from `alecf.com` via the `CNAME` file, with DNS pointed at GitHub Pages. Project sites (thicket, dr-creep-in-zig) are served under `alecf.com/<repo>/` as well.

## Keeping projects current

The page is fully static: nothing is fetched in the browser. Every Monday, `.github/workflows/update-projects.yml` runs `survey.py --apply`, which updates each project's `data-updated`, `data-commits`, `data-release` and `data-released` from GitHub and pushes to `main`. Anything that needs judgment (new project sites, repos not on the page) goes in that run's summary in the Actions tab.

For those, in Claude Code, `/update-projects` (in `.claude/skills/update-projects/`) checks every project against GitHub (last real commit, commit count, new sites and releases, repos not on the page yet) and updates `index.html`. The survey alone: `python3 .claude/skills/update-projects/survey.py`.

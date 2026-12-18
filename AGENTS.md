# Agent rules

Personal homepage (`index.html`) served by GitHub Pages, which builds it with Jekyll for the log (`_posts/`, feed at `/log/feed.xml`). `index.html` has front matter, so Liquid runs over all of it: wrap any literal `{{` or `{%` you add in `{% raw %}…{% endraw %}`. Project cards are refreshed with the `/update-projects` skill and the weekly `update-projects` workflow.

## Code review before every pull request

Before opening any pull request, run `/code-review` in a fresh subagent (one that has not seen the implementation work). Fix or explicitly address its findings, then open the PR.

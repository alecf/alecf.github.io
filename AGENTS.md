# Agent rules

Static personal homepage (`index.html`) served by GitHub Pages. Project cards are refreshed with the `/update-projects` skill and the weekly `update-projects` workflow.

## Code review before every pull request

Before opening any pull request, run `/code-review` in a fresh subagent (one that has not seen the implementation work). Fix or explicitly address its findings, then open the PR.

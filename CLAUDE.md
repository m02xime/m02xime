# Instructions for Claude Code

## Commits and pull requests

- No Claude attribution: no `Co-Authored-By: Claude …` trailer, no `Claude-Session` trailer, no "Generated with Claude Code" line.
- The author and committer are the repository owner, never `Claude <noreply@anthropic.com>`. If `git config user.email` returns `noreply@anthropic.com`, take the name and email from the existing human commits (`git log --no-merges --format='%an <%ae>'`, bots excluded) and commit with `git -c user.name="…" -c user.email="…" commit`.

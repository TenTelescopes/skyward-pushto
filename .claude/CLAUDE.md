# Commits in this repository

Every commit must show only Ten Telescopes. Claude must never appear as an author, committer or co-author.

- Commit as TenTelescopes, on every machine and in every cloud or scheduled session:
  `git -c user.name=TenTelescopes -c user.email=152337069+TenTelescopes@users.noreply.github.com commit ...`
- No `Co-Authored-By:` line, no `Claude-Session:` line, no "Generated with Claude" line, in commits or pull requests.
- Before pushing, check with `git log -1 --format="%an <%ae> | %cn <%ce>"` that both names are TenTelescopes.

See `notes/HANDOFF.md` for how the project is worked on.

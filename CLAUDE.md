# Notes for Claude Code

## Commit author in cloud sessions

A cloud session's default git identity is `Claude`. When `gh api user --jq .login` prints
`automation-kb`, run this once per clone, before the first commit, so that commits are
credited to `automation-kb`, the account its pull requests open under:

```bash
git config author.name automation-kb
git config author.email 330158135+automation-kb@users.noreply.github.com
```

With any other account signed in, leave the author as it is. In every case leave `user.name`,
`user.email` and the signing settings alone: the committer stays `Claude`, which is what keeps
the commit's signature verified on GitHub.

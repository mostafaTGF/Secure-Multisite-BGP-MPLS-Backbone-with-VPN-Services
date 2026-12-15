# Repository instructions

- Obtain the repository owner's explicit permission before creating or amending a commit and before pushing. Permission to edit files is not permission to commit or push.
- For authorized commits, verify the effective author and committer with `git var GIT_AUTHOR_IDENT` and `git var GIT_COMMITTER_IDENT`. Use the owner's existing Git identity. If either identity is missing or unexpected, stop and ask; never invent an identity or substitute a tool account.
- Never list OpenCode or any other AI tool as an author, committer, co-author, or contributor. Do not add AI attribution to commit messages, including trailers, signatures, or generated-by notices. Preserve legitimate human attribution.
- Before rewriting history, create and verify a backup. Obtain separate approval for the target branch and expected remote commit before a force push. Use `--force-with-lease` with that expected commit; never use `--force`.

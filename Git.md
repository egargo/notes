# Git Notes

```sh
# Print the full SHA-1 hash of the current commit
git rev-parse HEAD

# Print the abbreviated SHA-1 hash of the current commit
git rev-parse --short HEAD

# Show a compact branch graph of the last 10 commits
git log -1 --oneline

# Show a compact branch graph of the last N commits
git log --oneline --graph --all -<NUMBER OF COMMITS TO DISPLAY>

# Interactively reorder, squash, edit, or drop recent commits
git rebase -i HEAD~<NUMBER OF COMMITS>
```

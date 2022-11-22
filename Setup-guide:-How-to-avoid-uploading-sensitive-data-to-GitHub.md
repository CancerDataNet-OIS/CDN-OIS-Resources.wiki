# How does sensitive data end up on GitHub?

Since we use Jupyter notebooks for our projects, it is important to keep in mind that the entirety of the notebooks are synchronised with GitHub by default, including outputs and metadata. Outputs might include things like patient pseudonyms, which needs to be strictly avoided. There are few also a few quality-of-life reasons to remove outputs and metadata from the notebooks: the size of the notebooks can also balloon if lots of data-heavy outputs are being generated; and the deltas for new commits can be misleading if metadata (such as the execution counter) changes without any substantive changes to the code.

To keep the the workflow simple, any new user to our projects using Git should follow this installation and configuration guide

Guide TBD

### Troubleshooting

**VS Code or GitHub Desktop are showing me modified files, but aren't displaying any changes!**

This problem can occur if you have made no changes to the script in a notebook, but saved it after running a cell. If you have no intention of committing any changes, this can make navigating a repo difficult, as GitHub Desktop cannot stash the unstaged, uncomitted changes. In this case, `git restore` is your friend:
```
git restore "[FILENAME]"
```
This will undo any saved changes and revert the named file to the last commit. If calling `git restore` in Git Bash, make sure you are in the correct repo and have your working branch checked out.

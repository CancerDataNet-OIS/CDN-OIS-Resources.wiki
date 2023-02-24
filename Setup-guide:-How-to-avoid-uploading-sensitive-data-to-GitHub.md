# How does sensitive data end up on GitHub?

Since we use Jupyter notebooks for our projects, it is important to keep in mind that the entirety of the notebooks are synchronised with GitHub by default, including outputs and metadata. Outputs might include things like patient pseudonyms, which needs to be strictly avoided. There are few also a few quality-of-life reasons to remove outputs and metadata from the notebooks: the size of the notebooks can also balloon if lots of data-heavy outputs are being generated; and the deltas for new commits can be misleading if metadata (such as the execution counter) changes without any substantive changes to the code.

To keep the the workflow simple, any new user to our projects using Git should follow this installation and configuration guide.

# Installation and setup

If you have not worked on a project using git before, follow all the steps below. If the global configuration has already been set up and you are starting a new project, skip to [step 3](https://github.com/CancerDataNet-OIS/CDN-OIS-Resources/wiki/Setup-guide:-How-to-avoid-uploading-sensitive-data-to-GitHub#3-call-the-filter-in-the-repos-gitattributes-file).

## 1. Python package and global installation

To remove metadata and outputs from our notebooks, we utilise the Python package `nbstripout`. It is called from each user's local Python installation. Because we use Anaconda and have separate conda environments for each project, this package should be installed in the base conda environment to ensure that git can access it, regardless of project.

1. Start Anaconda in a terminal and, if not by default, activate the base environment.
```
conda activate base
```
2. Install `nbstripout` and `nbconvert`.
```
pip install nbstripout nbconvert
```
3. Once installed in Python, set up the git filter.
```
nbstripout --install --global
```

## 2. Git configuration

Once the filter has been set up in git via the `nbstripout` Python package, it is important to check the implementation and make some adjustments to the global configuration.

1. Open Git Bash. The particular repo and branch aren't important, since we are interested in the global git configuration.
2. Open the global git configuration and verify that the `nbstripout` filter has been properly set up. This will open the global `.gitconfig` data in your default editor (most likely VS Code).
```
git config --global --edit
```
3. Check the path which calls the nbstripout filter. It should be the base Python installation.
![image](https://user-images.githubusercontent.com/97443537/204024285-b6cd5131-62f6-4696-bf0b-93fb753be066.png)

4. To prevent the filter from failing silently, add the following argument under the configuration for `[filter "nbstripout"]`: 
```
required = true
```
5. Save and close `.gitconfig`.

Once complete, the global git configuration has been set up so the `nbstripout` filter can be called in any repo.


## 3. Call the filter in the repo's .gitattributes file
_Guide TBD_

If one does not already exist, create a text file ".gitattributes" in the repo's root directory (can also create separate .gitattributes files in individual directories as required).

Add the following line to the file:
```
*.ipynb filter=nbstripout
```

# Troubleshooting

**VS Code or GitHub Desktop are showing me modified files, but aren't displaying any changes!**

This problem can occur if you have made no changes to the script in a notebook, but saved it after running a cell. If you have no intention of committing any changes, this can make navigating a repo difficult, as GitHub Desktop cannot stash the unstaged, uncomitted changes. In this case, `git restore` is your friend:
```
git restore "[FILENAME]"
```
This will undo any saved changes and revert the named file to the last commit. If calling `git restore` in Git Bash, make sure you are in the correct repo and have your working branch checked out.

### References
[Git Cheatsheet](https://education.github.com/git-cheat-sheet-education.pdf)

[Guide to Git Attributes](https://git-scm.com/book/en/v2/Customizing-Git-Git-Attributes)

[git config Tutorial](https://www.atlassian.com/git/tutorials/setting-up-a-repository/git-config)

[Documentation for npstripout](https://pypi.org/project/nbstripout/0.6.1/)

[33eyes' filter config with nbconvert](https://gist.github.com/33eyes/431e3d432f73371509d176d0dfb95b6e)

[Till Hoffmann's config with nbconvert](https://tillahoffmann.github.io/2017/04/17/versioning-jupyter-notebooks-with-git.html)

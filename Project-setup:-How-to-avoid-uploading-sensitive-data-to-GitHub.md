# How does sensitive data end up on GitHub?

Since we use Jupyter notebooks for our projects, it is important to keep in mind that the entirety of the notebooks are synchronised with GitHub by default, including outputs and metadata. Outputs might include things like patient pseudonyms, which needs to be strictly avoided. There are few also a few quality-of-life reasons to remove outputs and metadata from the notebooks: the size of the notebooks can also balloon if lots of data heavy outputs are being generated; and the deltas for new commits can be misleading if metadata (such as the execution counter) changes without any substantive changes to the code.

Guide TBD
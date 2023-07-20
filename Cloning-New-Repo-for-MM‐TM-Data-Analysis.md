### Check if the local code is updated on github
1. Make sure that the local Datenanalyse repo is updated and all changes are commited and pushed to the online repo.
2. This can be done by 
```console
git status
``` 
and seeing no new changes in the repo.

### Fork Datenanalyse for the current quarter
1. Go to the Datenanalyse online repository page and click on Fork->create a new fork
2. Make sure to select the current owner and put the right name for the current quarter (e.g. `2023-Q1`).
3. Click on Create fork.

### Update the URL of the local repo
1. Copy the URL of the new forked repo (e.g `https://github.com/TM-MM-Analysis/2023-Q1.git`).
2. Now in your local terminal navigate to the Datenanalyse folder of the respective quarter (e.g. 2023-Q1).
3. Use this command to link the upstream url of the repository to the forked repository: 
```console
git remote set-url origin https://github.com/TM-MM-Analysis/2023-Q1.git
``` 
4. Clone the main Datenanalyse repo into the new quarter folder on O: (e.g. 2023-Q2) and onto your local machine. Work on your local machine while updating the repo on O: after completing milestones.
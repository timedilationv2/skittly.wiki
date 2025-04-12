
# Skittly-Hub Repo Log
### April 12, 2025  

## Summary of Current Status  

I've completed the syncing of frontend website files into the `website` folder inside the `skittly-hub` repository. Initially encountered permissions errors due to accidental copying of `.git` directories, but resolved by explicitly excluding `.git`, `jobhub`, and `node_modules`.  

### Final files currently in `website` folder:  

```
README.md  
build/  
package.json  
package.jsony  # might be a duplicate or typo, needs recheck later  
package-lock.json  
public/  
skittly-ui/  
src/  
```

The documentation (`docs`) folder has already been populated correctly with the markdown files from the original wiki:  

```
Additional-Resources.md  
Home.md  
Issues-Log-Day_RoadMap.-12.4.25.md  
Issues-Log.md  
RM12.5.25.md  
Roadmap.md  
_Footer.md  
_Sidebar.md  
solutions-for-roadmap-12.4.25.md  
solutions_proposed-implementations-12.5.25.md  
willow_concerns12.5.25.md  
```

As of now, the only folder still empty and needing immediate population is the `app` directory.

## Clearly defined next step  

Populate the `app` folder with the main frontend React app files from the original `skittly-frontend` source:

```bash
rsync -av --progress ~/Desktop/skittly-frontend/ app/ --exclude '.git' --exclude 'jobhub' --exclude 'node_modules'
```

Once complete, verify the folder content quickly:

```bash
ls app/
```

After the above step, the final repo structure will clearly look like:

```
skittly-hub/  
├── docs/        # markdown docs  
├── website/     # static frontend website  
└── app/         # main frontend application (React)  
```

After confirming above, next action will be deployment to Github Pages.

---

Arsalan Arif Khan  
Edmonds, WA

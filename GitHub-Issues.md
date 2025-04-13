
# GitHub Issues & Troubleshooting

Explore each documented issue below using the Vicky Navigation links:

[Deployment Script (gh-pages) Missing](#deployment-script-gh-pages-missing)  
[GitHub Push Rejection (Merge Conflict)](#github-push-rejection-merge-conflict)  
[Incorrect Branch (main vs. master) on GitHub Wiki](#incorrect-branch-main-vs-master-on-github-wiki)  
[GitHub Pages Deployment Not Displaying Correctly](#github-pages-deployment-not-displaying-correctly)  
[No UI or Tailwind CSS Styling Showing](#no-ui-or-tailwind-css-styling-showing)  
[Terminal Errors Due to Markdown Pasting (zsh event errors)](#terminal-errors-due-to-markdown-pasting-zsh-event-errors)  
[Reporting Future Issues](#reporting-future-issues)  
[Additional Resources](#additional-resources)  
[← Back to Main Wiki](https://github.com/timedilationv2/skittly/wiki)

---

## Deployment Script (gh-pages) Missing

**Error Example**  
```
npm error Missing script: "deploy"
```

**Cause**  
Deploy script missing from `package.json`.

**Solution**  
1. Add deployment scripts clearly:
   ```json
   "scripts": {
     "start": "react-scripts start",
     "build": "react-scripts build",
     "predeploy": "npm run build",
     "deploy": "gh-pages -d build"
   }
   ```
2. Install `gh-pages` dependency:
   ```bash
   npm install --save-dev gh-pages
   ```

---

## GitHub Push Rejection (Merge Conflict)

**Error Example**  
```
error: failed to push some refs to ...
Updates were rejected because remote contains work
```

**Cause**  
Remote repository had changes not reflected locally.

**Solution**  
Merge changes from remote clearly:
```bash
git pull origin main --no-edit
git push origin main
```

---

## Incorrect Branch (main vs. master) on GitHub Wiki

**Error Example**  
```
error: src refspec main does not match any
```

**Cause**  
Wiki repository default branch named `master`, but local commands mistakenly used `main`.

**Solution**  
Correct push command clearly to use proper branch:
```bash
git push origin master
```

---

## GitHub Pages Deployment Not Displaying Correctly

**Cause**  
Missing `"homepage"` field in `package.json` causing incorrect routing.

**Solution**  
1. Set correct homepage URL explicitly:
   ```json
   "homepage": "https://timedilationv2.github.io/skittly/"
   ```
2. Redeploy:
   ```bash
   npm run deploy
   ```

---

## No UI or Tailwind CSS Styling Showing

**Cause**  
Misconfigured Tailwind paths or missing CSS imports.

**Solution**  
1. Verify `tailwind.config.js` clearly specifies paths:
   ```js
   content: ["./src/**/*.{js,jsx}"]
   ```
2. Ensure `index.css` includes correct Tailwind imports clearly:
   ```css
   @tailwind base;
   @tailwind components;
   @tailwind utilities;
   ```
3. Restart development server clearly:
   ```bash
   npm start
   ```

---

## Terminal Errors Due to Markdown Pasting (zsh event errors)

**Error Example**  
```
zsh: event not found
```

**Cause**  
Markdown or special characters pasted directly into the shell prompt.

**Solution**  
Always edit files clearly using editors (like `nano`), or via bash scripts using the EOF method, rather than pasting directly at the prompt.

**Example**  
```bash
nano App.js
```
or
```bash
cat <<EOF > App.js
// Your JS code clearly here
EOF
```

---

## Reporting Future Issues

Clearly document any new issues encountered by opening a new GitHub issue directly at:  
[Skittly Repository Issues](https://github.com/timedilationv2/skittly/issues)

Include a concise description, error logs, and steps to reproduce the problem for faster troubleshooting.

---

## Additional Resources

[Frontend Application](Frontend-Application)  
[Backend & API Documentation](Backend-and-API)  
[Packages & Releases](Packages-and-Releases)

---

[← Back to Main Wiki](https://github.com/timedilationv2/skittly/wiki)

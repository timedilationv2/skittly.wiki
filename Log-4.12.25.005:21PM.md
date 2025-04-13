# Skittly Unified Landing Page Integration Log

## [Initial Goal](#initial-goal)

Create a single, unified landing page deployed via GitHub Pages consolidating the following components:

[[Frontend - React Application]]  
[[Backend/Hub - API & CLI Tools]]  
[[GitHub Wiki Documentation]]  
[[GitHub Issues (Dynamic)]]  
[[Packages & Releases]]  
[[CI/CD Status Badges]]  
[[OpenAccess Branding & Imagery]]

## [Steps Taken](#steps-taken)

### [[Step 1: Initial Consolidation]]

- Cloned repositories:  
  [skittly](https://github.com/timedilationv2/skittly),  
  [skittly-frontend](https://github.com/timedilationv2/skittly-frontend),  
  [skittly-hub](https://github.com/timedilationv2/skittly-hub)

- Merged all repos into a single directory structure.

- Created new directory `/website` for unified React deployment.

### [[Step 2: React Setup and Dependency Issues]]

- Set up React application via `npm init` and installed React, Tailwind, Axios, and react-markdown.

- Encountered multiple errors in `package.json`:  
  - JSON Parsing issues due to hidden control characters and missing commas.  
  - Repeated manual edits caused consistent parse failures (`npm EJSONPARSE errors`).

- Resolved by fully recreating `package.json` using terminal-based "cat" commands instead of manual editing.

### [[Step 3: TailwindCSS Integration]]

- Installed Tailwind dependencies: `tailwindcss`, `autoprefixer`, `postcss`.

- Issues encountered:
  - Initial UI lacked any visual styling despite successful compilation.
  - Tailwind configuration (`tailwind.config.js`) was initially misconfigured.

- Resolved by clearly specifying correct paths in `tailwind.config.js`.

### [[Step 4: GitHub Issues Component]]

- Implemented a React component (`Issues.js`) to dynamically fetch and display open GitHub issues via GitHub API.

- Successfully fetched issues, verified by local testing.

### [[Step 5: GitHub Pages Deployment]]

- Added `"gh-pages"` npm package to handle deployments.
- Set GitHub Pages deployment branch (`gh-pages`) via repository settings.

- Deployment issues:
  - `gh-pages`

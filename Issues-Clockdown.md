https://github.com/timedilationv2/skittly-hub/issues

## Issue 1: Verify Site Deployment and URL

**Description:**  
Ensure that the deployed site is available and loading correctly from GitHub Pages.

**Steps to Reproduce / Verify:**
- Visit [https://timedilationv2.github.io/skittly-hub/](https://timedilationv2.github.io/skittly-hub/).
- Perform a hard refresh using:
  - macOS: `Cmd + Shift + R`
  - Windows: `Ctrl + Shift + R`
- Verify that the React app homepage loads and all assets (CSS, JavaScript, images, etc.) are loading properly.
- Open your browser’s developer console (F12 or right-click → Inspect) and check for any errors or missing files.

**Expected Result:**  
The site should load from the `/website/build` directory without errors, and all assets should display as expected.

## Issue 2: Verify GitHub Pages Configuration

**Description:**  
Confirm that the GitHub Pages settings in the repository are properly configured to serve the correct folder containing the built files.

**Steps to Reproduce / Verify:**
- Navigate to the repository `timedilationv2/skittly-hub` on GitHub.
- Go to **Settings** → **Pages**.
- Verify that the source is set to:
  - **Branch:** `main`
  - **Folder:** `/website/build`
- If any changes are made, save the settings and wait 2–3 minutes for the update to take effect.

**Expected Result:**  
GitHub Pages should serve the static content from the `/website/build` folder, making the site accessible via the provided URL.

## Issue 3: Investigate Build and Deployment Errors in GitHub Actions

**Description:**  
Check for build or deployment errors that might be preventing the site from loading correctly.

**Steps to Reproduce / Verify:**
- Navigate to the **Actions** tab in your GitHub repository.
- Review the latest workflow runs associated with the site deployment.
- For any failed workflow, click on the run and review the error logs.
- Document any errors or warnings and address them accordingly.

**Expected Result:**  
All workflow runs should complete successfully without errors. Any build or deployment issues should be addressed so that the site builds and deploys correctly.

## Issue 4: Debugging with Browser Developer Tools

**Description:**  
Use browser developer tools to identify and troubleshoot JavaScript or network errors affecting site functionality.

**Steps to Reproduce / Verify:**
- Open the deployed site in your browser.
- Open the developer tools (press F12 or right-click and select "Inspect").
- Check the **Console** tab for any JavaScript errors or exceptions.
- Check the **Network** tab for any failed requests (e.g., 404 errors for missing assets).
- Record any errors that occur and investigate their causes.

**Expected Result:**  
The Console and Network panels should display no critical errors that affect the site’s functionality. Any remaining issues should be resolved based on the findings.


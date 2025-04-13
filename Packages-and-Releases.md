# Packages and Releases

This document provides a clear explanation and detailed guide on managing, creating, and releasing packages within the Skittly project ecosystem.

---

## Overview

Packages allow you to bundle reusable code or components into clearly defined units. In Skittly, packages include UI components, backend utilities, CLI tools, and SDKs. Packaging facilitates easier sharing, consistent version control, and efficient dependency management across your projects.

---

## Package Management Platforms

The Skittly project currently leverages the following platforms for managing packages:

- **npm (Node Package Manager)**  
  Primarily for frontend UI components, CLI utilities, and SDK modules.

- **GitHub Packages**  
  For internal/private packages or releases tightly integrated with GitHub.

---

## Current Skittly Packages

| Package Name                | Platform              | Description                        | Latest Version |
|-----------------------------|-----------------------|------------------------------------|----------------|
| `@timedilationv2/skittly-ui`| [npm](https://npmjs.com) | React components optimized for ATS integrations and UI consistency. | `0.1.0`        |

_To view or install packages, visit:_  
[GitHub Packages for Skittly](https://github.com/timedilationv2?tab=packages)

---

## Installing Packages

Install packages from npm or GitHub Packages using standard package managers:

**npm:**
```bash
npm install @timedilationv2/skittly-ui
yarn:

bash
Copy
Edit
yarn add @timedilationv2/skittly-ui
Creating New Packages
Follow these general steps clearly when creating a new package within the Skittly ecosystem:

Step 1: Initialize New Package
bash
Copy
Edit
mkdir skittly-new-package
cd skittly-new-package
npm init -y
Step 2: Develop Package Clearly
Add source code, functions, components, and clearly document your package.

Example structure:

go
Copy
Edit
skittly-new-package/
├── src/
│   └── index.js
├── package.json
└── README.md
Step 3: Clearly Document Package Usage
In your README.md, provide clear installation and usage instructions.

markdown
Copy
Edit
# Skittly New Package

Short package description.

## Installation

\`\`\`bash
npm install skittly-new-package
\`\`\`

## Usage

\`\`\`javascript
import { newFeature } from 'skittly-new-package';

newFeature();
\`\`\`
Publishing Your Package
Publish to npm:

Ensure you have an npm account and are logged in:

bash
Copy
Edit
npm login
npm publish
Publish to GitHub Packages:

Update your package.json with GitHub registry details clearly:

json
Copy
Edit
"publishConfig": {
  "registry": "https://npm.pkg.github.com/@timedilationv2"
}
Authenticate and publish:

bash
Copy
Edit
npm login --registry=https://npm.pkg.github.com
npm publish
Versioning Your Packages
Follow semantic versioning clearly (MAJOR.MINOR.PATCH):

Major: Breaking changes.

Minor: New features (backwards-compatible).

Patch: Bug fixes or small changes.

Example command for updating versions:

bash
Copy
Edit
npm version minor
git push --follow-tags
npm publish
Best Practices for Managing Packages
Clearly maintain meaningful CHANGELOG.md.

Clearly document each release with detailed release notes.

Clearly test each package version thoroughly before release.

Consistently follow semantic versioning.

Keep dependencies updated regularly.

Additional Resources
[npm Official Documentation](https://docs.npmjs.com/)

[GitHub Packages Documentation](https://docs.github.com/en/packages)

[Semantic Versioning (semver)](https://semver.org/)

Note: Package management documentation and procedures will evolve alongside the Skittly project, reflecting current best practices.

[← Back to Main Wiki](https://github.com/timedilationv2/skittly/wiki)


---

### **How to Quickly Add This to Your Wiki (Terminal-based):**

Paste into your terminal clearly from the local `skittly.wiki` directory:

```bash
cd ~/Desktop/skittly.wiki

cat <<EOF > Packages-and-Releases.md
# Packages and Releases

This document provides a clear explanation and detailed guide on managing, creating, and releasing packages within the Skittly project ecosystem.

---

## Overview

Packages allow you to bundle reusable code or components into clearly defined units. In Skittly, packages include UI components, backend utilities, CLI tools, and SDKs. Packaging facilitates easier sharing, consistent version control, and efficient dependency management across your projects.

---

## Package Management Platforms

The Skittly project currently leverages the following platforms for managing packages:

- **npm (Node Package Manager)**  
  Primarily for frontend UI components, CLI utilities, and SDK modules.

- **GitHub Packages**  
  For internal/private packages or releases tightly integrated with GitHub.

---

## Current Skittly Packages

| Package Name                | Platform              | Description                        | Latest Version |
|-----------------------------|-----------------------|------------------------------------|----------------|
| \`@timedilationv2/skittly-ui\`| [npm](https://npmjs.com) | React components optimized for ATS integrations and UI consistency. | \`0.1.0\`        |

_To view or install packages, visit:_  
[GitHub Packages for Skittly](https://github.com/timedilationv2?tab=packages)

---

## Installing Packages

Install packages from npm or GitHub Packages using standard package managers:

**npm:**
\`\`\`bash
npm install @timedilationv2/skittly-ui
\`\`\`

**yarn:**
\`\`\`bash
yarn add @timedilationv2/skittly-ui
\`\`\`

---

## Creating New Packages

Follow these general steps clearly when creating a new package within the Skittly ecosystem:

### Step 1: Initialize New Package

\`\`\`bash
mkdir skittly-new-package
cd skittly-new-package
npm init -y
\`\`\`

### Step 2: Develop Package Clearly

Add source code, functions, components, and clearly document your package.

### Step 3: Clearly Document Package Usage

Clearly detail installation and usage instructions in your \`README.md\`.

---

## Publishing Your Package

Clearly follow publishing guidelines provided above for npm or GitHub Packages.

---

## Versioning Your Packages

Clearly adhere to semantic versioning (\`MAJOR.MINOR.PATCH\`).

---

## Best Practices for Managing Packages

Follow the best practices described clearly above for effective package management.

---

## Additional Resources

- [npm Official Documentation](https://docs.npmjs.com/)
- [GitHub Packages Documentation](https://docs.github.com/en/packages)
- [Semantic Versioning (semver)](https://semver.org/)

---

> **Note:** Package management documentation and procedures will evolve alongside the Skittly project, reflecting current best practices.

[← Back to Main Wiki](https://github.com/timedilationv2/skittly/wiki)
EOF

git add Packages-and-Releases.md
git commit -m "Add detailed Packages and Releases wiki page"
git push origin master

echo "Packages and Releases page clearly added and pushed successfully."

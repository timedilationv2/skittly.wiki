Packages and Releases
This document explains clearly how to manage, create, and publish packages in the Skittly project.

Overview
Packages are reusable pieces of code or components grouped together for easy sharing. Skittly uses packages for UI elements, backend utilities, CLI tools, and SDKs. Packages help maintain consistent versions and simplify dependency management.

Platforms for Packages
Skittly uses two main platforms:

npm (Node Package Manager)
Mainly used for frontend components, command-line tools, and SDKs.

GitHub Packages
Used for private or internal packages closely connected to GitHub.

Current Packages
Package Name: @timedilationv2/skittly-ui
Platform: npm
Description: React components optimized for ATS integration and consistent UI.
Latest Version: 0.1.0

View or install packages here:
https://github.com/timedilationv2?tab=packages

How to Install
npm:

nginx
Copy
Edit
npm install @timedilationv2/skittly-ui
yarn:

sql
Copy
Edit
yarn add @timedilationv2/skittly-ui
Creating a New Package
Step 1: Initialize a new package

go
Copy
Edit
mkdir skittly-new-package
cd skittly-new-package
npm init -y
Step 2: Write your package code and documentation clearly.

Step 3: Document clearly how to install and use your package in a README.md file.

Publishing Your Package
Publishing to npm:

nginx
Copy
Edit
npm login
npm publish
Publishing to GitHub Packages:

Add this to your package.json:

perl
Copy
Edit
"publishConfig": {
  "registry": "https://npm.pkg.github.com/@timedilationv2"
}
Then publish:

nginx
Copy
Edit
npm login --registry=https://npm.pkg.github.com
npm publish
Versioning Your Packages
Use semantic versioning (MAJOR.MINOR.PATCH):

Major: Breaking changes

Minor: New features, no breaking changes

Patch: Bug fixes, minor improvements

Update versions:

pgsql
Copy
Edit
npm version minor
git push --follow-tags
npm publish
Best Practices
Clearly document changes in a CHANGELOG.md

Write detailed release notes for each version

Always test thoroughly before publishing

Keep package dependencies updated regularly

Resources
npm docs:
https://docs.npmjs.com/

GitHub Packages docs:
https://docs.github.com/en/packages

Semantic Versioning:
https://semver.org/

Note: Package management practices will evolve alongside the Skittly project.

Back to Main Wiki:
https://github.com/timedilationv2/skittly/wiki









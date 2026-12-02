This folder is for the plugin to generate ReactJS files used by WP blocks. For this, the Node.js package manager "npm" is used.

Preparation for work:
Need to download the required libraries in this folder by executing the command "npm install".

Work progress:
The "src" folder contains files for editing. Changes made during editing are tested by activating the command "npm run start". This command continuously reads the files in the "src" folder and rebuilds the final files in the plugin "/assets/blocks" folder when changes are detected.

Completion of work:
After making changes, update the version in "package.json" and "package-lock.json" with one of these commands:
- "npm version patch --no-git-tag-version" for bug fixes and small changes (e.g. 1.0.3 -> 1.0.4).
- "npm version minor --no-git-tag-version" for new features or larger changes (e.g. 1.0.3 -> 1.1.0).
The final files for the LIVE plugin are generated with the command "npm run build".

P.S. This folder and its contents do not need to be added when creating the plugin installation zip file. This folder is for programming only.

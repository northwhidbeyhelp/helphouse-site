North Whidbey Help House website

Published with GitHub Pages at https://northwhidbeyhelp.org

Editing
- Open web.html (Website tool) in the food-bank-tools folder, open this folder, make changes.
- On "Changes & publishing", download the zip of changed files.
- In the GitHub repository choose Add file > Upload files, drag in the files from the zip
  (keep their folders, for example _data/hours.yml), and commit. The site updates in about a minute.

Settings in GitHub (Settings > Pages)
- Source: Deploy from a branch, main, / (root)
- Custom domain: northwhidbeyhelp.org (the CNAME file holds this)
- Enforce HTTPS: on

DNS for northwhidbeyhelp.org
- @ A records: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- www CNAME: <github account name>.github.io
- Do not change the Microsoft 365 records (MX, TXT, autodiscover).

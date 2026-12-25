TORRES COLLECTIVE ACADEMY — V9 CRIMSON EDITION

Files
- index.html: website structure
- styles.css: original styles plus V9 crimson/burgundy redesign
- app.js: existing academy interactions and browser-local progress

Deploy to your existing Render Static Site
1. Upload these three files to the ROOT of your GitHub repository, replacing the previous versions.
2. Commit the changes to main.
3. In Render, keep Root Directory blank, Build Command set to: echo "Static site ready"
4. Keep Publish Directory set to: .
5. Deploy the latest commit.

No render.yaml is included so it cannot override the working Render dashboard settings.

Note: Existing progress and business records remain stored in the user's browser via localStorage. This is not cloud sync or secure multi-user authentication.

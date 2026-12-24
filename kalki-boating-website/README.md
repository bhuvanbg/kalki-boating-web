# Kalki Adventures Kundapura

Static website. No install or build step.

## Preview in VS Code
Open this folder, install the "Live Server" extension, then right-click `index.html` > Open with Live Server.

## Push to GitHub
Create an empty repository on github.com, then in the VS Code terminal:

    git init
    git add .
    git commit -m "Kalki website"
    git branch -M main
    git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
    git push -u origin main

## Deploy on Vercel
1. On vercel.com choose Add New > Project and import the repository.
2. Framework Preset: Other. Leave the build command empty.
3. Click Deploy. Later pushes to `main` redeploy automatically.

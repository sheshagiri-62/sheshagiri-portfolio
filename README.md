# Sheshagiri S — Portfolio

A dependency-free, responsive HTML, CSS and JavaScript portfolio. There is no backend, build requirement, ChatGPT login, or API key.

## Preview locally

Open `public/index.html` directly in a browser, or run the following from the repository root:

```sh
python -m http.server 8000 --directory public
```

Open http://localhost:8000 in your browser.

## Deploy on Vercel through GitHub

1. Extract the ZIP into a folder.
2. Create a GitHub repository (e.g. `sheshagiri-portfolio`) and upload the extracted contents, including `public/`, `vercel.json` and `.gitignore`. A private GitHub repository also keeps source access limited.
3. In Vercel, choose Add New → Project and import that GitHub repository.
4. Select Framework Preset: Other. Root Directory: repository root. Leave the install and build commands empty (override if necessary). Output Directory: public. The included vercel.json already specifies these settings.
5. Deploy and copy the production domain shown in the project dashboard, not the preview deployment URL.
6. In Settings → Deployment Protection, ensure the production domain is accessible without authentication (Standard Protection ordinarily leaves production domains public). Test it in an incognito window before sharing with recruiters.

## Customize

- `public/index.html`: profile, education, certifications, skills and contact information.
- `public/style.css`: styles and responsive layouts.
- `public/script.js`: case study details, project filters and interactions.
- `public/assets/sheshagiri.jpg`: profile photograph.
- `public/assets/Sheshagiri_S_Resume.pdf`: downloadable one-page résumé.

Review the photo, email and resume contact details before making the website public. Project-specific repository and demo links can be added when their exact URLs are available. Project diagrams are schematic illustrations rather than product screenshots.

Official Vercel documentation:
- https://vercel.com/docs/builds/configure-a-build
- https://vercel.com/docs/deployment-protection

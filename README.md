# Amirul Hakam — Academic Website

A standalone academic portfolio for GitHub Pages. No build step, dependencies, or framework is required. The website is written in English and contains an illustrative, calculated Black–Scholes chart embedded in the HTML.

## 1. Publish with GitHub Pages (without coding)

1. Sign in to GitHub and visit https://github.com/new.
2. For a personal site, name the new repository `YOUR-USERNAME.github.io` using your actual GitHub username. Select **Public**. Enable **Add README** to initialize it. If a repository with this exact name already exists, inspect its content before proceeding; do not overwrite it blindly.
3. Create the repository, open **Code**, click **Add file → Upload files**.
4. Extract the ZIP package first. Upload `index.html` at the root of your repository (not inside a subfolder). Upload `.nojekyll` if available; it is optional. You can also upload the README after replacing or editing the existing README.
5. Select **Commit changes**.
6. Open **Settings → Pages → Build and deployment**. Choose **Deploy from a branch**. Under **Branch**, choose `main` and `/(root)`, then **Save**.
7. After deployment, view `https://YOUR-USERNAME.github.io`. Check the Pages settings or Actions tab for the status if the website is not visible immediately.

Official documentation: https://docs.github.com/en/pages/quickstart

## 2. Review before publishing

The academic content comes from the December 2026 academic CV. Review the author lists, publication metadata, dates, appointment, grant titles and teaching list before making the site public. The included financial chart is calculated for illustration, not a claim about research results.

No personal email, identifiable profile URLs, photo, or CV PDF is included. Add only details you intend to make public. A public repository is not suitable for private files or unreleased research.

## 3. Add a photograph, CV and profile links

Upload a suitable professional photo (e.g. `portrait.jpg`) and a public-safe CV (e.g. `cv.pdf`) in the root of the repository. Edit `index.html` on GitHub with the pencil icon; locate **EDIT PROFILE SETTINGS HERE** near the bottom. Enter your verified information:

```js
const profile = {
  portrait: "portrait.jpg",
  cv: "cv.pdf",
  email: "",       // add your professional public email
  scholar: "",     // your full Google Scholar profile URL
  orcid: "",       // your full ORCID profile URL
  github: "",      // your full GitHub profile URL
  researchgate: "",
  linkedin: "",
  resources: ""
};
```

Empty fields are not shown. Do not leave placeholder links in your public website. The included DOI links are transcribed from the CV; verify them against the original publications. Save with **Commit changes**.

## 4. Update the research and publications

Open `index.html`. Search for the headings **Research interests**, **Selected research projects and grants**, **Selected publications**, or **Mathematics education**.
Each publication has a category (`data-type="journal"` or `data-type="conference"`) so the category filter works without changing the script. Copy a publication block to add another, and update the author list, year, title, venue and DOI. The filter counts update automatically.

You can preview locally by opening `index.html` in your browser. Check both desktop and mobile views before committing.

## 5. Recommended improvements

- Add Google Scholar, ORCID, GitHub and other verified profiles.
- Link public research code and reproducibility repositories.
- Replace the illustrative plot with a public figure from your own research if appropriate.
- Keep published, accepted, preprint and working papers clearly separated.
- Update the site when new research or publications become available.

# GitHub upload and publishing steps

## 1. Create the repository
- Sign in to GitHub.
- Create a new **Public** repository named `lcm-calculator-guide`.
- Do not initialise it with a README, licence, or .gitignore if you plan to upload these files as-is.

## 2. Upload
- Extract this ZIP file.
- Open the new repository.
- Choose **Add file → Upload files**.
- Upload the contents of this folder (including the `docs` folder and `.nojekyll`).
- Commit the files to the `main` branch.

## 3. Enable GitHub Pages (optional)
- Open **Settings → Pages**.
- Under Build and deployment, choose **Deploy from a branch**.
- Select branch `main` and folder `/docs`, then Save.
- GitHub will show the published Pages URL after deployment.

## 4. Finish the sitemap
If you enable Pages, edit `docs/sitemap.xml` and replace:
`https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY/`
with the exact published Pages URL. Commit the change.

## 5. Indexing
- Confirm the repository is Public and the Pages URL loads without a login.
- In Google Search Console, use URL Inspection for the public Pages URL and select **Request Indexing** if the option is available.
- You can submit the sitemap URL shown on the published Pages site in Search Console.
- Link discovery and indexing are controlled by Google. Submission does not guarantee indexing or ranking.

## SEO notes
- The README includes a contextual link using the anchor text **LCM Calculator**.
- The Pages guide includes the same relevant link and a canonical URL pointing to the main calculator site.
- GitHub controls its own link attributes and crawling rules. A link appearing in Markdown does not guarantee a followed link or a ranking benefit.
- Keep the repository useful and public. Do not create many near-identical repositories or repeatedly publish thin pages just to build links.

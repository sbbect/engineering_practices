# SB_Org GitHub Pages deployment

The site is a static, self-contained `index.html`. All library pages are embedded into the HTML data section and can be browsed without a backend.

## GitHub Pages deployment
1. Go to **Settings → Pages** for this repository.
2. Under **Build and deployment**, select **GitHub Actions** as the source. GitHub Pages may require plan eligibility for private repositories.
3. Open **Actions → Deploy SB_Org North Star to GitHub Pages**, and choose **Run workflow** if no deployment has started.
4. Inspect the deployment job and open **https://sbbect.github.io/engineering_practices/** once the job succeeds.

**Visibility warning:** On GitHub.com, Pages sites are generally publicly viewable even if the repository is private. Do not place private employer data, client records, or candidate evaluations in the site.

## Updating content
The embedded JSON in `index.html` is the currently deployed snapshot. Editing individual Markdown files under `docs/` alone does not update the website. Update the embedded site data alongside documentation changes. A main-branch push affecting `index.html` redeploys the site.

## Verification
Check that the homepage, 49 embedded guides, search, interview pages, and Copy/Download Markdown controls work. Changes in the repository are not proof that the Pages site has deployed. 

# GitHub Pages deployment guide

Repository: `grampians-maternity-neonatal-escalation-support-tool`  
Account: `rufus-glhsn`  
Expected URL: `https://rufus-glhsn.github.io/grampians-maternity-neonatal-escalation-support-tool/`

## First publication

1. Sign in to GitHub as `rufus-glhsn`.
2. Select **New repository**.
3. Repository name: `grampians-maternity-neonatal-escalation-support-tool`.
4. Select **Public**. GitHub Pages is free for public repositories.
5. Do not initialise the repository with another README, licence or `.gitignore`.
6. Select **Create repository**.
7. On the repository page, choose **Add file > Upload files**.
8. Open the unzipped package and upload the contents, not the outer folder. The repository root must contain `index.html`, `README.md`, `TERMS.md`, `LICENSE.md`, `.nojekyll`, `404.html`, and the `assets` folder.
9. Commit message: `Initial production release V7.1`. Select **Commit changes**.
10. Open **Settings > Pages**.
11. Under **Build and deployment**, choose **Deploy from a branch**.
12. Branch: `main`; folder: `/(root)`; select **Save**.
13. Wait 1-5 minutes. Refresh the Pages settings until the published address appears.
14. Open `https://rufus-glhsn.github.io/grampians-maternity-neonatal-escalation-support-tool/`.
15. Test Search, Show All, Browse by Service, Care Phases and Categories, and Service Profiles on desktop and mobile.

## Future updates

1. Build and test the new version locally.
2. In GitHub, create a tag or Release for the current version before replacement, for example `v7.1`.
3. Upload the complete new production package and replace the old `index.html` and `assets` folder. Do not mix assets from two releases.
4. Commit with a clear message, for example `Publish V7.2 dataset update`.
5. Wait for GitHub Pages to redeploy, then hard-refresh with `Ctrl+F5`.
6. Test the public site. If necessary, restore the previous tagged release.

## Optional custom domain later

A custom domain requires access to the domain's DNS. In **Settings > Pages**, enter the approved domain under **Custom domain**, then create the DNS record GitHub specifies and enable **Enforce HTTPS** after verification. Do not add a `CNAME` file until the domain is approved and configured.

## Files that must never be uploaded

- Excel dataset workbook
- Source PDF
- Clinical reviewer correspondence
- SharePoint URLs or credentials
- Unminified source files
- Source-map files (`.map`)
- Previous working versions

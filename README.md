# Delivery notes · Elevate Labs Task 6

I built a responsive static site documenting four DevOps lessons. Open [index.html](index.html) locally to preview it. The page uses [CSS](style.css) and inline SVG. Relative paths keep assets under the repository URL.

## Publishing

![Deployment flow from feature branch through review and main to GitHub Pages](docs/architecture.png)

Merge the site into main. In Settings → Pages, choose **Deploy from a branch**, select **main** and **/ (root)**, then save. The empty .nojekyll file lets Pages serve the static files directly.

After deployment, open the published URL in a private window. Confirm the dark background, all four notes and both navigation links. To roll back, revert the release through a pull request and verify the previous version after redeployment.

## Local verification

Chromium checks passed at 320, 390, 810 and 1440 pixels for stylesheet loading, horizontal overflow, article count and navigation.

[Desktop preview](docs/1440.png) shows the two-column introduction and four rows. [Mobile preview](docs/390.png) shows the stacked layout.
# devops-portfolio-github-pages

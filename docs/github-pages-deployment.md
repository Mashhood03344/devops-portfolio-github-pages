# GitHub Pages deployment and validation

[Repository overview](../README.md)

## Review and merge the website

![Feature branch commit and push](screenshots/06-feature-branch-commit-push.png)

*Figure 5. Feature branch commit and push. Pushing the commit makes the changes available for review on GitHub.*

![Portfolio pull request](screenshots/07-portfolio-pull-request.png)

*Figure 6. Portfolio pull request. The pull request groups the website changes for review before publication.*

![Merged pull request](screenshots/08-pull-request-merged.png)

*Figure 7. Merged pull request. The merge records the website changes in the target branch.*

## Publish through GitHub Pages

![GitHub Pages settings](screenshots/09-github-pages-configuration.png)

*Figure 8. GitHub Pages settings. The Pages settings identify the publishing source for this repository.*

![Successful Pages deployment](screenshots/10-github-pages-deployment-success.png)

*Figure 9. Successful Pages deployment. The deployment record shows that GitHub Pages completed publication.*

## Check the live website

![Published portfolio at desktop width](screenshots/11-live-portfolio-desktop-validation.png)

*Figure 10. Published portfolio at desktop width. The desktop view shows the layout served from the live URL.*

![Published portfolio at mobile width](screenshots/12-live-portfolio-mobile-validation.png)

*Figure 11. Published portfolio at mobile width. The narrow viewport shows how the published layout adapts to smaller screens.*

## Release checks

| Check | Expected result |
| --- | --- |
| Published revision | The Pages deployment corresponds to the intended merged revision. |
| Desktop | Styles load, sections align and navigation links reach their destinations. |
| Mobile | Text wraps without clipping and the page has no unintended horizontal scrolling. |

If styles load locally but disappear on GitHub Pages, inspect failed requests in the browser Network panel. Check filename capitalization and whether asset paths resolve under the repository's published URL.

To undo a faulty release, revert the affected change through a pull request. After the new Pages deployment completes, repeat both browser checks.

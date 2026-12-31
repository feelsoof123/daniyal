# Contributing to Sheikh Daniyal Ansari — Official Website & Tools

Thank you for your interest in improving this project! Every bug report, feature suggestion, and pull request is genuinely appreciated.

## How You Can Contribute

1. **Report a Bug:** Found a calculation error, broken link, or layout issue? Open a [Bug Report](.github/ISSUE_TEMPLATE/bug_report.md).
2. **Suggest a New Tool or Feature:** Have an idea for a handy calculator or improvement? Open a [Feature Request](.github/ISSUE_TEMPLATE/feature_request.md).
3. **Submit a Pull Request:** Fix a bug, refine UI/UX, or add a new calculator inside `tools/`.

## Adding a New Calculator / Tool

To keep the repository clean and consistent, please follow these conventions:

1. Place the new tool HTML file inside `tools/` using a clear, lowercase kebab-case filename (e.g., `tools/paint-calculator.html`).
2. Include the standard head tags referencing root/parent assets:
   ```html
   <link rel="icon" href="../favicon.ico" sizes="any">
   <link rel="icon" type="image/png" sizes="32x32" href="../assets/icons/favicon-32x32.png">
   <link rel="icon" type="image/png" sizes="16x16" href="../assets/icons/favicon-16x16.png">
   <link rel="apple-touch-icon" href="../assets/icons/apple-touch-icon.png">
   <link rel="manifest" href="../manifest.json">
   ```
3. Add a back-navigation link pointing to `../freetools.html`.
4. Add a matching tool card inside `freetools.html`.
5. Update `sitemap.xml` and the tools table in `README.md`.
6. Test on both desktop and mobile viewports before opening your PR.

## Local Preview

```bash
python -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

## Pull Request Guidelines

- Keep changes focused and well-organized.
- Do not add unnecessary frameworks, build tools, or duplicate assets.
- Keep all images inside `assets/images/` and icons inside `assets/icons/`.
- Verify zero console errors and zero broken links.
- Briefly describe your change in the PR template.

## Contact

Questions? Reach out directly via [WhatsApp](https://wa.me/923111855512) or email `feelsoof123@gmail.com`.

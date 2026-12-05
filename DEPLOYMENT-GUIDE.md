# GitHub Pages deployment guide · do not deploy before approval

Proposed public repository: `minaflow-888/mina-ai-readiness`. Proposed URL: `https://minaflow-888.github.io/mina-ai-readiness/`. Neither has been verified as published in this preparation. This is a static, free portfolio pilot; review [GitHub Pages' current suitability and limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) before use. GitHub Pages is not intended as hosting for an online business or sensitive transactions.

## Before touching GitHub

Complete [RELEASE-CHECKLIST.md](RELEASE-CHECKLIST.md), especially author approval of visuals, copyright, privacy wording, native Swedish review and browser/PDF tests. Inspect `pilot-release` to ensure it contains only the ten named public deliverables. The standalone development version, frozen baselines, source scripts, historical versions, private prompts and conversations must stay outside the public repository. Do not add company assessment data or secrets. Confirm the repository name is available and that the author wants the repository public.

## Beginner-friendly steps after explicit approval

1. Sign in to the confirmed GitHub account `minaflow-888`. Create a **new public repository** named `mina-ai-readiness`. Review GitHub's repository visibility warning. Do not initialize with a conflicting `index.html`.
2. Upload the **contents** of the local `pilot-release` folder to the **repository root**, including `index.html` and the nine Markdown files. Do **not** upload the parent `pilot-release` folder as a nested directory. GitHub Pages' branch publishing source is the repository root or `/docs`, not an arbitrary `pilot-release` subfolder ([publishing source instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)).
3. Check the repository file list before committing. It should show only the approved release files. Commit with a clear message such as `Prepare Mina public pilot`.
4. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then **Save**. Follow [GitHub's Pages setup guide](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) if the interface has changed.
5. Wait for the Pages build and visit the proposed URL. Confirm that the address and certificate are correct, and enable or verify **Enforce HTTPS** where available ([HTTPS guidance](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https)).
6. In a private browser window, inspect page source and network requests. Confirm that no assessment answer is sent, that no unexpected third-party asset loads, and that the privacy notice accurately describes the observed hosting. Inspect GitHub's actual response headers; do not assume custom CSP or other security headers can be configured through this static HTML alone.
7. Run the full real-browser, mobile, keyboard, screen-reader, zoom, language and PDF checks in the final test report. Test both print settings for background graphics. Check About/GitHub link, exports, reset and offline behaviour after the initial page load. Ask a small group of voluntary business testers to review relevance without sharing sensitive answers.
8. Record the deployment date, test browser versions, findings and explicit author sign-off. If any gate fails, disable Pages or revert the candidate before announcing the pilot.

Loading the hosted page contacts GitHub. [GitHub's Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) says visitor IP addresses are logged and stored for security; this differs from assessment answers remaining in browser memory. Confirm current terms and any applicable GDPR obligations before publication. No deployment was performed during release preparation.

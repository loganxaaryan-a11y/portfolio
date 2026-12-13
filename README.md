# Logan • Selected work

The public portfolio lives at https://loganxaaryan-a11y.github.io/portfolio/. It runs directly from the repository root. No build step or server routes are needed. Each project has a stable #project=... link. The gallery and project counts use the same data in index.html.

## Connecting a domain

1. Verify control of the chosen domain in GitHub Pages and add the verified hostname in the repository Pages settings. Do this before pointing DNS at Pages.
2. Use a www CNAME pointing to loganxaaryan-a11y.github.io without a path, or the current GitHub Pages instructions for an apex domain. Enable HTTPS when the certificate is ready.
3. Replace the portfolio base URL in index.html (canonical URL, sharing tags and image URLs) and in this file. Test both hosts, shared links and mobile layout. Do not change the independent app URLs.

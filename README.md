# ACE Pocket Public Site

This folder is the public site that should be published before App Store submission.

Recommended deployment options:

- GitHub Pages
- Cloudflare Pages
- Vercel static project
- Netlify static site

Required public URLs after deployment:

- Privacy Policy: `/privacy.html`
- Support: `/support.html`

Before submitting to App Store Connect, replace `REPLACE_WITH_SUPPORT_CONTACT` in `support.html` with a real support email address, contact form URL, or issue tracker URL that the app owner monitors.

Use the repository helper from the project root to update the site contact and app metadata together:

```sh
scripts/configure-release-values.sh \
  --team-id ABCDE12345 \
  --privacy-url https://example.com/ace-pocket/privacy.html \
  --support-url https://example.com/ace-pocket/support.html \
  --support-contact support@example.com
```

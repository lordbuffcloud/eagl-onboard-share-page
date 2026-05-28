# EAGL onboard share page

Sanitized public demo of a static onboarding page with:
- a polished self-registration form
- unit-specific invite link generation
- URL token scrubbing after access
- QR-based invite sharing

## Public-safe changes in this repo
- real access code replaced with `REPLACE_WITH_ACCESS_CODE`
- internal SharePoint paths replaced with `/sites/example/...`
- footer/internal markings replaced with demo-safe text

## Local preview
```bash
python3 -m http.server 8765
# open http://127.0.0.1:8765/eagl-onboard.html?access=REPLACE_WITH_ACCESS_CODE&unit=Example%20Unit
```

## Configure for your environment
Search for `REPLACE_WITH_ACCESS_CODE` and replace it with your actual onboarding code before deployment.

If you are using SharePoint, update the `CONFIG` block near the bottom of the file to match your list name and site page URLs.

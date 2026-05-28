# EAGL onboard share page

Sanitized public demo of the newer Gmail-based onboarding page with:
- the updated roster-submission flow and training-date field
- a polished unit-specific invite link generator
- URL token scrubbing after access
- QR-based invite sharing
- permission handling that checks site-admin status, configured SharePoint groups, or an admin list fallback

## Public-safe changes in this repo
- real access code replaced with `REPLACE_WITH_ACCESS_CODE`
- internal SharePoint URLs replaced with `/sites/example/...`
- list and group names replaced with example values in the `CONFIG` block
- footer/internal markings replaced with demo-safe text

## Local preview
```bash
python3 -m http.server 8765
# open http://127.0.0.1:8765/eagl-onboard.html?access=REPLACE_WITH_ACCESS_CODE
```

## Configure for your environment
Update the `CONFIG` block near the bottom of the file before deployment:
- `listName`
- `adminListName`
- `adminGroupNames`
- `homePageUrl`
- `onboardPageUrl`
- `infoPageUrl`

Replace `REPLACE_WITH_ACCESS_CODE` with your actual onboarding code.

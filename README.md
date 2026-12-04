# Tunisia Winning the World Cup

A PES 2006-inspired WebGL 3D football mini-game: **Tunisia vs France** World Cup final, featuring momentum and VAR.

## Run

```bash
python3 -m http.server 8765 --directory .
```

Open http://localhost:8765/

## Controls

- Move: WASD / Arrow keys
- Pass / Switch: J
- Shoot (hold): K
- Sprint: Shift

## Copyright

Copyright (c) 2026 Hazem Soussi. All rights reserved.

## LinkedIn sharing (GitHub Actions)

This repo includes a workflow: `.github/workflows/share-linkedin.yml`.

### Setup
Add repository secrets in GitHub:
- `LINKEDIN_ACCESS_TOKEN` (required): LinkedIn OAuth access token with `w_member_social` permission.
- `LINKEDIN_PERSON_URN` (optional): your member URN (`urn:li:person:...`). If omitted, the workflow tries to resolve it from the LinkedIn API.

### Use
- Run manually from **Actions → Share project on LinkedIn → Run workflow** (you can provide custom post text).
- Or publish a GitHub Release to trigger it automatically.

The workflow posts a public LinkedIn update with the repository link.

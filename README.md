# BiggBossM GitLab Pages website

## Files
- `index.html` — home page
- `voting.html` — portrait/mobile-friendly fan poll
- `live.html` — Restream MP4 player page
- `config.js` — change website address and Restream video URL
- `style.css` — design
- `.gitlab-ci.yml` — GitLab Pages deployment pipeline

## Setup
1. Create a GitLab project.
2. Upload all files, including the hidden `.gitlab-ci.yml`.
3. In `config.js`, change `websiteBaseUrl` to your GitLab Pages URL.
4. Change `restreamVideoUrl` when you have a new playback URL.
5. Commit to the default branch and check Build > Pipelines / Deploy > Pages.

The MP4 preview URL supplied in the conversation is prefilled. Restream preview URLs can expire and may not permit external playback. If it fails, use a stable official playback URL or Restream embed code.

## Voting limitation
This is a local browser demo using `localStorage`. Votes are not shared between visitors, and browser storage can be cleared. Do not use it as a secure public poll. For shared results, connect a backend such as Firebase/Supabase or an external poll provider.

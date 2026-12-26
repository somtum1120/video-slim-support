# Video Slim support site guidance

- GitHub `somtum1120/video-slim-support` is the source of truth; edit on `home-mac` (`~/homespace/projects/video-slim-support` or a task worktree).
- Build and deploy Sites only from a pushed commit SHA on `home-mac`.
- Keep this site static: no database, login, analytics, cookies, forms, or runtime secrets.
- The support and privacy claims must match the shipping iOS binary.
- Never commit deployment credentials or Apple account information.
- Before release, run `npm test`, `npm run build`, and `npm audit --omit=dev`.
- Public deployment requires explicit user approval and a post-deploy check of `/` and `/privacy`.


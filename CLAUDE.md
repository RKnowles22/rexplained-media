# rexplained-media

Public, temporary hosting for Rex-plained (and other channel) videos, only so Metricool can fetch them.
The project lives in dcknowles04/youtube-automation (`channels/rexplained/`, see its CLAUDE.md "Publishing an episode").

Rules:
- Files here are public. Only put finished, ready-to-post videos and thumbnails here, under `rexplained/epNN/`.
- Media goes through **Git LFS** (`.gitattributes` tracks mp4/mov/png/jpg), so the 4K master is pushed as rendered,
  no re-encode. A session can push to its own branch instead of `main`; the public URL is
  `https://media.githubusercontent.com/media/RKnowles22/rexplained-media/<branch>/rexplained/epNN/<file>`
  (not raw.githubusercontent.com, which returns the LFS pointer). Check each URL returns 200 with the right size.
- As soon as Metricool has accepted the posts (each post's media turns into a static.metricool.com URL), take the
  files out of the branch's history: reset the branch to the commit before the media and force-push it. A plain
  delete commit would leave the videos in the public history. LFS storage is not freed by this.
- Ep 3 (Dec 4, 2026): 315 MB 4K master accepted by Metricool and copied byte-identical.

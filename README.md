# calm-reddit

old.reddit in ink and paper.
A calm skin for [old.reddit.com](https://old.reddit.com), one stylesheet, no script.

Part of the [calm suite](https://github.com/therealshakil/calm).

## What it does

It's a reader's sheet.
Titles and comments read in Yrsa, a serif.
Scores, ranks and bylines fade back so the words carry the page.
Pictures rest in grey and come back to colour when you look at them.
It follows your OS into light or dark.

The voting arrows on posts, the share-save-hide row and the submit boxes go.
Comments keep their arrows, quiet until you hover.
Each post keeps its comment count, and a dim score as a hint of how busy it is.

reddit stays recognisable.
The alien and the name stay in the corner, redrawn in ink.
Its eyes keep a little of reddit's orange, in calm's clay.

## Install (Firefox)

Firefox reads site styles from `userContent.css` in your profile's `chrome` folder.
It only follows an `@import` to a file inside that folder, so put the sheet there.

1. In `about:config`, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. Copy or link [`calm-reddit.css`](./calm-reddit.css) into `<your-profile>/chrome/`.
3. In `<your-profile>/chrome/userContent.css`, add `@import url("calm-reddit.css");` above every other rule.
4. Restart Firefox.

Your profile folder is listed in `about:profiles`.
If `userContent.css` is itself a symlink, Firefox won't follow imports from it, so keep it a real file.

## Fonts

Yrsa is embedded in the sheet.
Atkinson Hyperlegible and IBM Plex Mono are used by name, so install them for the full look.
Without them it falls back gently to your system faces.

## Notes

It applies to old.reddit.com only; the new reddit is left alone.
A subreddit's own header image is kept, resting in grey.
old.reddit refuses automated fetches, so selectors were checked against reddit's
[published templates](https://github.com/reddit-archive/reddit) on 6 Dec 2026.
A stale one fails safe and just stops applying.

## Licence

MIT, see [`LICENSE`](./LICENSE).
Yrsa is under the SIL Open Font License, embedded via [Fontsource](https://fontsource.org).

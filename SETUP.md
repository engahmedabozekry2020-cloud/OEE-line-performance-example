# How to put this on your GitHub profile

GitHub shows a README on your profile page when you own a repository whose name is exactly your username.

1. If you do not have a GitHub account yet, create one (free) and pick a username, for example `ahmedabozekry`.
2. Create a new **public** repository named exactly that username, nothing else.
3. Open it, choose **Add file** then **Upload files**.
4. Drag in `README.md` and the whole `assets` folder. Keep the folder name `assets` exactly, because the README points at `assets/hero-light.svg` and the other three cards.
5. Commit. Open your profile page: the README appears above your repositories.

## Notes

- Each card has a light and a dark version. The viewer's theme picks the right one, on desktop and on the phone app.
- The cards are plain SVG files stored in your repo. No outside service, no tracking pixel, no script, no font download.
- Motion (the slow sweep, the flowing timeline, the spinning detail) is pure CSS inside the files, and it switches off for anyone whose device asks for reduced motion.
- Delete this file before uploading if you like. It is not shown on your profile either way.
- If you rename the `assets` folder, update the four image paths in `README.md`.
- Nothing in this profile states a phone number, an email address or a photo. The last line of `README.md` is an HTML comment with a reminder about where to add contact details when you want them.

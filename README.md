# Trash Dash updates

Built game files for the Uncle Boi's Trash Dash desktop app, which checks here
for a newer version when it has internet. `latest.json` is a signed list of
files; `files/` holds them by their SHA-256. Nothing here is meant to be edited
by hand: updates are made with `npm run release -- --publish` in the game's
project.

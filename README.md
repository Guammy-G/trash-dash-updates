# Uncle Boi's Trash Dash

A garbage-truck driving game for kids, played with a controller. **Beta.**

## Download

Get it from [Releases](https://github.com/Guammy-G/trash-dash-updates/releases): pick the zip
for your computer, and the release page says how to open it the first time.

The game plays fully offline. When it has internet it updates itself in the
background, and if an update ever goes wrong it goes back to the version that
worked. Saves stay on your computer and are never touched by updates.

## What's in this repository

Built game files only, for those updates: `latest.json` is a signed list of
files and `files/` holds them by their SHA-256. Nothing here is edited by hand;
updates are made with `npm run release -- --publish` in the game's project.

# Collections

A small web app for cataloguing personal collections, currently books and maps. It runs on
phones and laptops, and edits made on one device show up on the others.

**App:** https://beaubg.github.io/books/

This repository holds only the app. The collection data and photos live in separate private
repositories, so the page asks for an access token before it shows anything.

## Features

- Books / Maps switcher, each with its own fields, filters and sort orders
- Search across every field, ignoring accents
- Linked filter menus: each lists only the values that fit the other filters
- Photos from the camera or photo library, with a choice of cover and a zoomable viewer
- ISBN barcode scanning and lookup for modern books (Open Library, then Google Books)
- Warning when a title or ISBN is already in the collection
- Export to CSV or JSON
- Can be added to a phone's home screen

## How it works

The app is a single static file, `index.html`, with no build step or server. GitHub Pages
serves it.

Each collection is one JSON file in a private GitHub repository, alongside `images/` and
`thumbs/` folders. The app reads and writes these through the GitHub contents API, so every
add, edit and delete is a commit and can be undone. Before saving, it fetches the latest
version of the file, so edits from two devices don't overwrite each other's items.

Photos are shrunk on the device before upload: 1800px on the longest side for books and
2500px for maps, plus a 320px thumbnail.

| File | Purpose |
|------|---------|
| `index.html` | The whole app: HTML, CSS and JavaScript |
| `manifest.webmanifest`, `icon-*.png` | Name and icons for the home screen |

## Setup

1. Create a private repository for each collection (by default `books-data` and `maps-data`).
2. Create a [fine-grained access token](https://github.com/settings/personal-access-tokens/new)
   limited to those repositories, with **Contents: Read and write**.
3. Open the app, enter the GitHub username and token in Settings, and choose
   **Save & connect**. The app offers to create any data file that doesn't exist yet.

The token is stored only in that device's browser. Never commit it to a repository.

To try the app without GitHub, choose **This device only** in Settings.

## Making changes

Edit `index.html`, commit and push to `main`. GitHub Pages updates within a minute or two.

Collections are defined in the `COLLECTIONS` object near the top of the script. To add one,
add an entry there and a matching button in the header's `#switch` group.

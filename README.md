# startpage

My personal browser start page: a search bar and tiles for the sites I use most.
Everything lives in a single `index.html`, with no build step and no dependencies.

**Live: <https://poettler-ric.github.io/startpage/>**

The page is served by GitHub Pages. Pushing to `master` updates it, usually
within a few minutes.

To run it locally, open `index.html` in a browser.

## Usage

The search box is focused on load and searches Google by default. Start the
query with a shortcut to search somewhere else, e.g. `yt cats`:

| Shortcut | Searches            |
| -------- | ------------------- |
| `yt`     | YouTube             |
| `li`     | Lichess (user name) |
| `w`      | Wikipedia (English) |
| `gh`     | GitHub              |

Each tile shows its key in the top right corner. Press `Esc` to leave the search
box, then the key to open the tile. `/` jumps back to the search box.

The tiles under "Local" (CUPS, Syncthing) point to `localhost`, so they only work
on a machine running those services.

## Customizing

Everything is configured in the script in `index.html`:

- **Tiles:** add an entry to a group in `groups`. `key` and `icon` are optional;
  without an icon the name is shown as text. Keys must be unique.

  ```js
  { name: "example", url: "https://example.com/", key: "x", icon: "icons/example.svg" },
  ```

- **Icons:** put the image file in `icons/`.
- **Search shortcuts:** add an entry to `shortcuts`. `{}` is replaced by the query.
- **Default search engine:** change `defaultEngine`.

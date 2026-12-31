# Kinship Canvas

A small, static, browser-only Graphviz family graph editor. No account, database, backend, or default family data is required.

## Local testing

Run in this directory:

```sh
python -m http.server 8080
```

Open http://localhost:8080/ and use **Open** to select your own `.gv` file, or **Start fresh**. The file is read into browser memory with the File API. **Save .gv** downloads a new file; it does not overwrite the original. No data is sent to the web server.

## Controls

- Click a node (including an unconnected node) to open the editing modal.
- Click **New node** to create a person or relationship. Unconnected nodes remain in the tray.
- **Connect upstream**: select a second node that points to the current node.
- **Connect downstream**: select a second node that the current node points to.
- Only person-to-relationship and relationship-to-person edges are allowed. Click an edge to remove it (Undo is available).
- Nodes with 0 or 1 connections can be deleted; nodes with exactly 1 connection can be detached into the unconnected tray.
- **Shift + left-drag** or **arrow keys** to pan, **Ctrl + wheel** or the floating controls to zoom. Escape cancels a pending connection.
- Changes rerender the graph automatically after a short debounce; **Render** forces a layout pass.

## GitHub Pages

Publish all files in this directory, including `viz-global.min.js`, at the root of a GitHub Pages site. The application makes no network requests for family data. It can run entirely offline after the static assets have loaded. The original uploaded `.gv` file is never stored by the site.

**Privacy note:** Browser memory is temporary; downloads remain on the user's computer. Browser extensions, the hosting provider, or malicious modifications to the site could still compromise data. Do not assume static hosting is a guarantee of confidentiality. Never commit a private family tree to a public repository.

## Supported DOT subset

The importer is intentionally tailored to the reconstructed family tree: one node declaration or edge per line, simple identifiers, `label`, `shape`, and `fillcolor` attributes. It does **not** support every DOT construct (subgraphs, multi-line statements, HTML labels, etc.). It rejects unrecognized statements rather than silently dropping them. It preserves node identifiers and the graph's connections, but does not preserve arbitrary comments or unsupported styling. Keep an original backup.

## Licensing

The app code is MIT licensed. Bundled Viz.js and Graphviz components carry their own licenses and attribution. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

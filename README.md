# notes-folders-archive

Storage for ANB course creator lecture files that are too big to send in chat (the chat upload limit is 30 MB).

## What goes in

For each course, two zips:

- `<course>-slides.zip`: the PDF slides, one file per lecture: `1.pdf`, `2.pdf`, `3.pdf`, ...
- `<course>-notes.zip`: the handwritten notes, numbered to match: `H1.pdf`, `H2.pdf`, `H3.pdf`, ...

Lecture `n` is built from `n.pdf` and `Hn.pdf`, so the numbers must line up.

Example for Linear Algebra:

```
linear-algebra-slides.zip   -> 1.pdf, 2.pdf, ...
linear-algebra-notes.zip    -> H1.pdf, H2.pdf, ...
```

## How to add files

### Zips over 100 MB: attach them to a release (up to 2 GB per file)

1. On GitHub, open **Releases** and click **Draft a new release**.
2. Create a tag named after the course, for example `linear-algebra`.
3. Drag both zips into the **Attach binaries** box.
4. Click **Publish release**.

Or from the command line:

```
gh release create linear-algebra linear-algebra-slides.zip linear-algebra-notes.zip \
  -R All-n-Beyond/notes-folders-archive --title "Linear Algebra"
```

To add a zip to an existing release:

```
gh release upload linear-algebra linear-algebra-notes.zip -R All-n-Beyond/notes-folders-archive
```

### Zips under 100 MB: commit them to a course folder

```
linear-algebra/
  linear-algebra-slides.zip
  linear-algebra-notes.zip
```

Commit and push as usual. GitHub rejects any single file over 100 MB, so use a release for anything bigger.

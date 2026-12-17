# notes-folders-archive

Storage for ANB course creator lecture files that are too big to send in chat (the chat upload limit is 30 MB).

Upload every zip with its original name, for example `Linear Algebra.zip`. Don't rename it to fit a pattern.

## How to add files

### Zips over 100 MB: attach them to a release (up to 2 GB per file)

GitHub rejects any single file over 100 MB in a commit, so big zips go in a release instead. A release is a download page in this repo, tied to a tag. Its files are stored on GitHub but are not part of the repo's commits. Each course gets its own release.

1. On GitHub, open **Releases** and click **Draft a new release**.
2. Create a tag named after the course, in lowercase with hyphens, for example `linear-algebra`.
3. Drag the zips into the **Attach binaries** box.
4. Click **Publish release**.

Or from the command line, run this in the folder that holds the zip:

```
gh release create linear-algebra "Linear Algebra.zip#Linear Algebra.zip" \
  -R All-n-Beyond/notes-folders-archive --title "Linear Algebra"
```

To add a zip to an existing release:

```
gh release upload linear-algebra "Linear Algebra.zip#Linear Algebra.zip" \
  -R All-n-Beyond/notes-folders-archive
```

GitHub turns spaces in release file names into dots, so `Linear Algebra.zip` is stored as `Linear.Algebra.zip`. The `#Linear Algebra.zip` after the file name sets the name shown on the release page, so the original name still shows. After you download the file, rename it back if you need the space.

### Zips under 100 MB: commit them to a course folder

```
Linear Algebra/
  Linear Algebra.zip
```

Commit and push as usual.

## What goes in

For each course, zip the slides and the handwritten notes:

- Slides: one PDF per lecture: `1.pdf`, `2.pdf`, `3.pdf`, ...
- Handwritten notes: numbered to match: `H1.pdf`, `H2.pdf`, `H3.pdf`, ...

Lecture `n` is built from `n.pdf` and `Hn.pdf`, so the numbers must line up.

Example: `Linear Algebra.zip` holds `Linear Algebra/1.pdf`, `Linear Algebra/2.pdf`, ...

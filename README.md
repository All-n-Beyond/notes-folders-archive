# notes-folders-archive

Storage for ANB course creator lecture files that are too big to send in chat (the chat upload limit is 30 MB).

Each course has its own release, and every zip for that course goes in it, whatever its size. Upload every zip with its original name, for example `Linear Algebra.zip`. Don't rename it to fit a pattern.

## Courses so far

| Course | Release | Slides | Handwritten notes |
|---|---|---|---|
| Linear Algebra | [`linear-algebra`](https://github.com/All-n-Beyond/notes-folders-archive/releases/tag/linear-algebra) | `Linear Algebra.zip` | `Linear Algebra PDFs.zip` |
| Probability | [`probability`](https://github.com/All-n-Beyond/notes-folders-archive/releases/tag/probability) | `Probability.zip` | `Probability PDFs.zip` |

## How to add a course

A release is a download page in this repo, tied to a tag. Its files are stored on GitHub but are not part of the repo's commits, so GitHub's 100 MB limit on files in commits doesn't apply. A release file can be up to 2 GB.

1. On GitHub, open **Releases** and click **Draft a new release**.
2. Click **Choose a tag**, type the course name in lowercase with hyphens (for example `linear-algebra`), and click **Create new tag ... on publish**. Leave **Target** as `main`.
3. For **Release title**, enter the course name, for example `Linear Algebra`.
4. Drag the course's zips into the **Attach binaries** box.
5. Click **Publish release**.

Or from the command line, run this in the folder that holds the zips:

```
gh release create linear-algebra \
  "Linear Algebra.zip#Linear Algebra.zip" \
  "Linear Algebra PDFs.zip#Linear Algebra PDFs.zip" \
  -R All-n-Beyond/notes-folders-archive --target main --title "Linear Algebra" --notes ""
```

To add a zip to an existing release:

```
gh release upload linear-algebra "Linear Algebra PDFs.zip#Linear Algebra PDFs.zip" \
  -R All-n-Beyond/notes-folders-archive
```

GitHub turns spaces in release file names into dots, so `Linear Algebra.zip` is stored as `Linear.Algebra.zip`. The `#Linear Algebra.zip` after the file name sets the name shown on the release page, so the original name still shows. After you download the file, rename it back if you need the space.

Every release also lists **Source code (zip)** and **Source code (tar.gz)**. GitHub adds these to every release automatically. They hold only this repo's files (this README), not the lecture zips, and they can't be removed.

## What goes in

Each course has two zips:

- `<Course>.zip`: the slides, one PDF per lecture: `1.pdf`, `2.pdf`, `3.pdf`, ...
- `<Course> PDFs.zip`: the handwritten notes, numbered to match, with the course code after the number: `H1la.pdf`, `H2la.pdf`, `H3la.pdf`, ...

Lecture `n` is built from `n.pdf` and `H<n><code>.pdf`, so the numbers must line up.

Course codes:

| Course | Code | Notes example |
|---|---|---|
| Linear Algebra | `la` | `H1la.pdf` |
| Probability | `pr` | `H1pr.pdf` |
| Operating System | `os` | `H1os.pdf` |

## Exceptions

- **Linear Algebra, lectures 1, 4 and 14:** there are no handwritten notes for these lectures, so `H1la.pdf`, `H4la.pdf` and `H14la.pdf` don't exist. These lectures have slides only.
- **Probability, lecture 13:** the handwritten notes come in two files, `H13pr.pdf` and `H13pr part 2.pdf`. The second part was first numbered `H14pr.pdf`, which pushed every later note one number too high. The old `H15pr.pdf` to `H20pr.pdf` were renumbered to `H14pr.pdf` to `H19pr.pdf`, so the notes now line up with slides `1.pdf` to `19.pdf`.

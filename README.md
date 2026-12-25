# notes-folders-archive

Storage for ANB course creator files that are too big to send in chat (the chat upload limit is 30 MB).

Each course has its own release, and every zip for that course goes in it, whatever its size. Upload every zip with its original name, for example `Linear Algebra.zip`. Don't rename it to fit a pattern.

## Courses so far

| Course | Release | Zips |
|---|---|---|
| Linear Algebra | [`linear-algebra`](https://github.com/All-n-Beyond/notes-folders-archive/releases/tag/linear-algebra) | `Linear Algebra.zip` (slides), `Linear Algebra PDFs.zip` (handwritten notes) |
| Probability | [`probability`](https://github.com/All-n-Beyond/notes-folders-archive/releases/tag/probability) | `Probability.zip` (slides), `Probability PDFs.zip` (handwritten notes) |
| DSA | [`DSA`](https://github.com/All-n-Beyond/notes-folders-archive/releases/tag/DSA) | `1_problem_list.zip`, `2_problem_details.zip`, `3_solutions.zip` (LeetCode problem set) |
| DSA explainer | [`dsa-explainer-2026-12-26`](https://github.com/All-n-Beyond/notes-folders-archive/releases/tag/dsa-explainer-2026-12-26) | `contracts.zip`, `images.zip`, `MANIFEST.json` (input of the DSA Visual Explainer skill) |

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

### Lecture courses

Each lecture course has two zips:

- `<Course>.zip`: the slides, one PDF per lecture: `1.pdf`, `2.pdf`, `3.pdf`, ...
- `<Course> PDFs.zip`: the handwritten notes, numbered to match, with the course code after the number: `H1la.pdf`, `H2la.pdf`, `H3la.pdf`, ...

Lecture `n` is built from `n.pdf` and `H<n><code>.pdf`, so the numbers must line up.

Course codes:

| Course | Code | Notes example |
|---|---|---|
| Linear Algebra | `la` | `H1la.pdf` |
| Probability | `pr` | `H1pr.pdf` |
| Operating System | `os` | `H1os.pdf` |

### DSA

DSA has no slides or handwritten notes. Its release holds a LeetCode problem set of 4,143 problems in three zips. Each problem's files are named after its number, padded to four digits, and its slug, for example `0001-two-sum`.

- `1_problem_list.zip`: `problem_list/problems.csv` and `problems.json`, one entry per problem: number, title, difficulty, acceptance rate, topic tags, link, and whether it's premium and has an editorial.
- `2_problem_details.zip`: `problem_details/0001-two-sum.json` and so on, one file per problem: description, examples, constraints, hints, starter code in each language, topic tags and similar questions.
- `3_solutions.zip`: `solutions/json/0001-two-sum.json` and `solutions/markdown/0001-two-sum.md`, one of each per problem: the official editorial if there is one, and the 3 most-voted community solutions in each of Python, C++ and Java.

Each folder also has a report with counts from the scrape: `report.json` in the problem list, `_report.json` in the other two.

### DSA explainer

The input of the DSA Visual Explainer skill, exported from the ANB database (backend `DSA.md`, "Explainer export"). Each export is a new release, `dsa-explainer-<date>`. A published tag is never changed, so the skill can pin one. Every release has three files:

- `contracts.zip`: `index.json` (one row per problem: id, title, difficulty, tags, picture counts, and whether the explainer can use it or why not), `input.schema.json` (the JSON Schema of one problem file) and `problems/0002-add-two-numbers.json` and so on. A problem file holds the problem and its C++ master solution.
- `images.zip`: `images/<name>`, every picture the problem files name: the problem descriptions' pictures and the master solutions' diagrams, as SVG. Each name ends in the first 12 hex digits of the picture's sha256, and the problem file gives the full hash.
- `MANIFEST.json`: the tag, the counts, and the sha256 and size of both zips.

These files are made by `npm run dsa:export-contract` and `scripts/dsa-data/7_explainer_release.py` in the backend repository. Don't upload them by hand.

## Exceptions

- **Linear Algebra, lectures 1, 4 and 14:** there are no handwritten notes for these lectures, so `H1la.pdf`, `H4la.pdf` and `H14la.pdf` don't exist. These lectures have slides only.
- **Probability, lecture 13:** the handwritten notes come in two files, `H13pr.pdf` and `H13pr part 2.pdf`. The second part was first numbered `H14pr.pdf`, which pushed every later note one number too high. The old `H15pr.pdf` to `H20pr.pdf` were renumbered to `H14pr.pdf` to `H19pr.pdf`, so the notes now line up with slides `1.pdf` to `19.pdf`.
- **DSA, tag:** the tag is `DSA` in capitals, not lowercase like the other course tags.
- **DSA, premium problems:** 795 of the 4,143 problems are premium-only. Their details file has the title, difficulty, tags and similar questions, but no description, examples, constraints, hints or starter code, and they have no community solutions.
- **DSA, editorials:** 1,217 problems have the editorial text. Another 917 have a premium-only editorial, so only its title was saved. The other 2,009 have no editorial.
- **DSA, community solutions:** some free problems have fewer than 3 solutions in a language, mostly database, JavaScript, pandas and shell problems. Six have none at all.
- **DSA, solutions report:** `solutions/_report.json` lists 9 problems as failed: numbers 195, 196 and 198 to 204. Their files are in the zip and complete, so the report is out of date on this.

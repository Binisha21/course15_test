# Course 15 (test copy): how to edit this course

This is a draft for review. It is not the live YouthMappers Academy course.

You can do all of this in the browser on GitHub.

## Where things are

| I want to change | Open |
|---|---|
| Words, quiz questions, links, sources | `lessons/`, one file per lesson |
| The menu, or the order of lessons | `index.html` |
| Colors, fonts, spacing | `css/course.css` (main colors are in the `:root` line near the top) |
| A photo or map | `img/` (upload a new file with the **same name**) |
| A voice recording | `audio/` (one file per topic, same name) |

Please leave `js/` alone unless something is broken.

| File | Lesson |
|---|---|
| `01-start.html` | Welcome and objectives |
| `02-risk.html` to `06-evidence.html` | 15.1 Understanding risk |
| `07-govern.html`, `08-decision.html` | 15.2 Governing risk |
| `09-invest.html` | 15.3 Investing in resilience |
| `10-ready.html` to `12-onemap.html` | 15.4 Ready, respond, recover |
| `13-role.html` to `15-resources.html` | Wrap up, quiz, resources |

## Change some words

1. Open the lesson file and click the pencil.
2. Press Ctrl+F (Cmd+F on a Mac) and search for the words.
3. Change only the words between `>` and `<`. Example: `<h3>Older village</h3>` becomes `<h3>Old village</h3>`.
4. Click **Commit changes**, and commit to the same branch.
5. Wait one to three minutes, then refresh the course page.

Each topic starts with a line like `<!-- ========== TOPIC: Four Words to Know ========== -->`.

**The same idea can appear twice:** once in the picture, and once in the text below it. The text below is what the voice says. If you change it, the recording no longer matches, so add the topic to the list at the end of this page.

**Keep picture text short.** Pictures have a fixed size, so longer text can run over.

## Change a quiz question

In `14-quiz.html`, each question is a `<div class="qz" data-a="1" …>`.

- `data-a` is the right answer, counting from 0. So `1` means the second answer.
- `data-why` is the explanation after a right answer.
- `data-rv` is the topic that the Review button opens. Leave it as it is.

## Undo a mistake

Open the file, click **History**, open the last good version, copy its content, and paste it back in.

## When the course is approved: adding it to the Academy

**First,** in `index.html`, delete the `TEST COPY` line and the `robots` line under it.

**Then** download this repository (**Code**, then **Download ZIP**) and unzip it. Put everything from it in the folder `Module15_Static/course15/` on your `Advanced_Modules` branch. Put the course page, `15-Introducing Disaster Risk Reduction and Management.md`, at the top level of that branch.

Make these two edits on that branch, then open the pull request to `mmann1123/YouthMappersAcademy`.

**1. `_toc.yml`**: add this line under the Course 13 line, with the same spaces in front.

```
  - file: 15-Introducing Disaster Risk Reduction and Management.md
```

**2. `_config.yml`**: add the course folder in two places.

```
exclude_patterns:
  - README.md
  - Module15_Static/**
```

```
    html_extra_path: ['googlee63085d15fc885b1.html','sitemap2.xml','Module15_Static']
```

After the merge, the course opens at `https://mmann1123.github.io/YouthMappersAcademy/course15/`.

The Academy numbers pages by position. Until there is a Course 14, this page shows as number 14.

## Recordings to redo

Topic | New words
---|---

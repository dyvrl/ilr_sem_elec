# Software & Electronics lessons (static site)

Plain HTML and CSS, no build step. Open `index.html` in any browser.

## Layout

    index.html              list of all lessons
    css/style.css           shared stylesheet for every page
    lessons/lesson01*.html  one set of pages per lesson:
                            lesson01.html (Overview: goals, safety)
                            lesson01-theory.html, lesson01-activities.html, lesson01-quiz.html,
                            lesson01-cheatsheet.html (one-page visual summary, prints on one A4 landscape sheet)
    figures/lesson01/       pictures used by that lesson

## Adding a new lesson

1. Copy the five `lessons/lesson01*.html` pages to `lessons/lessonNN*.html` (two digits: lesson02, lesson03...),
   and update the links in the tab bar (`<nav class="lesson-tabs">`) and the bottom navigation of each page.
2. Put its pictures in `figures/lessonNN/` and link them as `../figures/lessonNN/name.png`.
3. In `index.html`, turn that lesson's line into a link: change `class="soon"` to
   `class="ready"`, wrap the title in `<a href="lessons/lessonNN.html">`. Add the `cheat-link` to its cheat sheet.
4. Update the "next lesson" link at the bottom of the previous lesson's Quiz page.

## Page building blocks (all styled in css/style.css)

- Answer / self-check toggle: `<details class="check"><summary>Question</summary><div class="answer">...</div></details>`
- "Stuck?" help: same, with `class="stuck"`
- Callouts: `<div class="box goal">`, `box warn`
- Activity frame: `<section class="activity">`

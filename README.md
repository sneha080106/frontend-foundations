# Frontend Foundations

A hands-on record of my frontend learning journey: HTML, CSS, Flexbox, Grid, Bootstrap and a first taste of JavaScript. Each folder is one lesson or mini-project, built by writing the code myself rather than just reading about it.

Everything here is plain static files. There is no build step, no package manager and no dependencies to install.

## What's Inside

The folders are numbered in the order I worked through them.

### HTML Basics (1–12)

| Folder | Topic |
| --- | --- |
| 1–3 | Heading, paragraph and void elements |
| 4 | Movie Ranking project |
| 5–6 | Nesting, indentation and list elements |
| 7–8 | Anchor and image elements |
| 9 | Birthday Invite project |
| 10 | File paths (relative paths across nested folders) |
| 11 | Multi-page websites |
| 12 | HTML Portfolio project, which links my earlier projects together |

### CSS Fundamentals (13–25)

| Folder | Topic |
| --- | --- |
| 13 | Adding CSS: inline, internal and external |
| 14 | CSS selectors |
| 15–16 | Colors and color vocabulary |
| 17 | Font properties |
| 18 | The box model |
| 19 | Motivation Meme project |
| 21 | Combining selectors |
| 22 | Positioning |
| 23 | CSS Flag project |
| 24 | The `display` property |
| 25 | Float |

### Responsive Layout (26–35)

| Folder | Topic |
| --- | --- |
| 26 | Responsiveness overview: media queries, Flexbox, Grid and Bootstrap |
| 27 | Media queries |
| 28 | Web Design Agency project |
| 29–30 | Flexbox: `display: flex` and flex direction |
| 31 | Flexbox Pricing Table project |
| 32–34 | CSS Grid: basics, sizing and placement |
| 35 | Mondrian project (Grid) |

### Bootstrap (36–38)

| Folder | Topic |
| --- | --- |
| 36 | Bootstrap introduction |
| 37 | Bootstrap components (navbar and more) |
| 38 | TinDog project (custom CSS and assets, for a Bootstrap landing page) |

### JavaScript (first steps)

| Folder | Topic |
| --- | --- |
| `Dicee+Challenge` | A two-player dice game. JavaScript picks two random numbers from 1 to 6, swaps the dice images with the DOM and shows who won. |
| `Drum+Kit` | Drum kit images only so far. The JavaScript and audio are still to come. |


## Folder Layout

Most lesson folders follow the same pattern:

```text
N. Topic/
├── index.html       # starting point for the exercise
├── goal.png         # screenshot of the target result
├── solution.html    # reference solution
├── style.css        # stylesheet (CSS lessons)
└── assets/images/   # images used by the page
```

## Running a Project Locally

1. Clone the repository.

   ```bash
   git clone https://github.com/sneha080106/frontend-foundations.git
   cd frontend-foundations
   ```

2. Open the `index.html` (or `solution.html`) file of any lesson in your browser. In VS Code you can also use the Live Server extension for auto-reload.

The Bootstrap lessons and some pages load Bootstrap and Google Fonts from a CDN, so an internet connection is needed to see them styled correctly.

## Concepts Covered

- Semantic HTML5, lists, links, images and relative file paths
- CSS selectors, specificity basics, colors, typography and the box model
- Positioning, `display`, float, Flexbox and CSS Grid
- Media queries and responsive design
- Bootstrap 5 components and its grid system
- JavaScript basics: variables, `Math.random`, conditionals and DOM manipulation (`querySelector`, `setAttribute`, `innerHTML`)

## Tech Stack

HTML5 · CSS3 · Bootstrap 5 · JavaScript (vanilla) · Git and GitHub

## Roadmap

- Finish the Drum Kit project (event listeners and audio)
- More JavaScript: DOM events, functions and arrays
- Working with APIs
- A larger project that combines everything above

## About

Built by [Sneha](https://github.com/sneha080106) as part of learning frontend development step by step.

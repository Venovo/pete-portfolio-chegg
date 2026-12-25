# Pete | Artist — Portfolio Practice

This one-page practice portfolio presents the sample artist Pete, his background, three projects, and contact links. It was created for the Chegg Skills HTML and CSS fundamentals capstone and uses the lesson's sample copy. The social links are intentionally empty placeholders, as permitted by the exercise.

The page was previewed locally in Chrome. The W3C validator was unavailable during a reported outage; FreeFormatter's in-browser HTML validator reported no errors. Replit screenshots are unavailable because the starter did not load. The repository's commit history records the submitted files.

## Layout and plan
The course mockup showed a centered header and navigation, followed by About, Portfolio, and Contact sections in a single column. The implementation keeps that structure with semantic header, nav, main, section, article, and footer elements. Fragment links connect the navigation to matching section IDs.

The revised local layout uses a responsive 700px maximum content width, centered headings and images, a circular portrait, and the specified background and link colors. A warm header and footer band and custom SVG placeholders distinguish this version from the mockup. The trade-off is that the illustrations do not reproduce the original photographs, but they keep the project self-contained and work when the starter assets are unavailable.

## Decisions and troubleshooting
The embedded Replit starter did not load, and an earlier import attempt required a paid plan, so the project was built locally in VS Code rather than in Replit. The HTML uses unique IDs for anchors and alt text for images. CSS uses display: block and auto margins to center images, plus a 50% radius and 2px navy border for the portrait.
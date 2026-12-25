# Ten design directions for the Studio site

Each folder holds two working pages in one design: `index.html` (the landing page) and `problem.html` (the problem page "Wind in a city street"). Open them in a browser; they need no build step and no JavaScript. The live site is unchanged.

Every word, link, number, picture and aria label is the same as on the live pages. Only the order of blocks on the landing page changes: the two enroll choices now come before the course description.

## The directions

### 1. Road signs (`01-road-signs`), MSU green is the main colour
- Idea: MSU green is also highway-sign green, so the two enroll choices are two big road signs and the team is a finger post.
- Best at: showing where to go. Each sign names who it is for, then its button.
- Main risk: the sign look is strong; on long problem pages it can feel heavy.

### 2. Two doors (`02-two-doors`), MSU green shares the lead with lilac
- Idea: one arched door for students, one for everyone else, always side by side, also on a phone.
- Best at: making it impossible to see only one button.
- Main risk: the doors are narrow on a phone, so their text is short lines of centred type.

### 3. Same sheet (`03-same-sheet`), MSU green is the main colour
- Idea: the page is the paper the course pictures are drawn on, with the same hand lettering, boxes and arrows.
- Best at: the course pictures; they have no frame and belong to the page.
- Main risk: hand lettering is informal and slower to read in the long technical sections.

### 4. Playbill (`04-playbill`), pink, red and dark maroon
- Idea: you direct a team, so the course is announced like a show, with two tickets and a cast list.
- Best at: character; nobody will mistake it for another course page.
- Main risk: far from MSU's look, and the red on pink has the lowest contrast of the ten (4.84, still passes AA).

### 5. Two inks (`05-two-inks`), coral and a lighter green
- Idea: the coral and green inks of the course pictures as big flat shapes that overprint where they meet.
- Best at: energy, and a clear colour for each audience.
- Main risk: very bold display type; some faculty may find it too playful.

### 6. Group chat (`06-group-chat`), blue and plum
- Idea: the page is a group chat. Your messages are blue on the right; the team answers in white.
- Best at: feeling familiar at once, and breaking long text into short pieces.
- Main risk: someone may think it is a real chat and look for a place to type.

### 7. File folders (`07-file-folders`), pastel folders on a dark desk
- Idea: every section is a folder, and the tab says who or what is inside.
- Best at: order. On long problem pages each question has its own colour and tab.
- Main risk: many colours, none of them MSU's; it says "office" more than "university".

### 8. Gallery (`08-gallery`), MSU green is the main colour
- Idea: a quiet white wall with one green painting; the enroll choices are wall labels and every problem picture is framed.
- Best at: calm reading and showing pictures; the most formal of the ten.
- Main risk: the least surprising one, and the painting is decoration, not information.

### 9. Star chart (`09-star-chart`), night blue and gold
- Idea: the team is a constellation and you are its brightest star.
- Best at: the one dark direction; the gold buttons stand out strongly.
- Main risk: long text on a dark page tires some readers, and white charts are bright against it.

### 10. Pick your player (`10-pick-your-player`), MSU green is the main colour
- Idea: a handheld-game screen where you pick your player: the backpack or the coffee mug.
- Best at: fun, and small icons that explain each role of the team.
- Main risk: the pixel type may look childish to faculty.

## Checks

Measured on the pages themselves at each size. "Yes" means that the text saying who it is for and the whole button are both inside the first screen and nothing covers them. No direction has a fixed bar over the content.

| Direction | Both buttons at 390x844 | At 360x640 | At 1280x720 | At 1440x900 | Lowest text contrast | Lowest focus-outline contrast | JavaScript off |
|---|---|---|---|---|---|---|---|
| 1 Road signs | yes | yes | yes | yes | 8.60 | 6.9 | same picture |
| 2 Two doors | yes | yes | yes | yes | 9.99 | 10.0 | same picture |
| 3 Same sheet | yes | yes | yes | yes | 6.84 | 6.8 | same picture |
| 4 Playbill | yes | yes | yes | yes | 4.84 | 7.5 | same picture |
| 5 Two inks | yes | yes | yes | yes | 5.74 | 5.7 | same picture |
| 6 Group chat | yes | yes | yes | yes | 7.41 | 7.4 | same picture |
| 7 File folders | yes | yes | yes | yes | 9.73 | 9.7 | same picture |
| 8 Gallery | yes | yes | yes | yes | 10.75 | 8.7 | same picture |
| 9 Star chart | yes | yes | yes | yes | 12.23 | 16.7 | same picture |
| 10 Pick your player | yes | yes | yes | yes | 7.74 | 7.7 | same picture |

- Contrast: computed ratio of every piece of text against its background, lowest value on both pages. AA asks for 4.5, or 3 for large text. In direction 9 the text can cross drawn stars; the ratio against a star is 4.80. Lettering inside the course pictures is not included.
- JavaScript off: the first phone screen of both pages was shot with JavaScript on and off; the pictures are pixel-identical. The pages contain no scripts at all.
- Also yes in all ten at 390x664, an estimate of the space an iPhone 12 leaves with Safari's bars showing.
- At 320x640, smaller than the brief asks, only direction 3 puts the bottom of the second button just below the first screen (21 px).
- Touch targets: every button and stand-alone link is at least 44 px high. Links inside a sentence are not enlarged.
- Heading order has no gaps, and nothing scrolls sideways at any tested size.
- Motion: only direction 5 moves by itself (the two shapes slide into place in under half a second). It is off for people who ask for reduced motion. This was checked in the code, not in a browser.
- Not tested: a real iPhone, Safari or Firefox, a screen reader, or large text settings. All pictures are from Chrome.

## Fonts

All fonts are under the SIL Open Font License 1.1. They are stored in each direction's `fonts` folder with their licence text; nothing is loaded from another site.

| Direction | Fonts |
|---|---|
| 1 | Overpass |
| 2 | Familjen Grotesk |
| 3 | Shantell Sans |
| 4 | Bevan, League Gothic, Rokkitt |
| 5 | Bagel Fat One, Albert Sans |
| 6 | Figtree |
| 7 | Libre Franklin |
| 8 | Spectral |
| 9 | Jost |
| 10 | Jersey 15, Atkinson Hyperlegible Next |

## Differences from the live pages to know about

- The visitor statistics script is left out, because it loads from another site. It goes back in when a direction is built.
- "Videos and course files" is a normal button or link near the top, no longer a bar fixed to the bottom.
- The first link in the breadcrumb of the problem page opens the landing page of the same direction. All other links go where they go today.
- Some directions add drawn decoration with no words: the painting in 8, the sky in 9, the small icons in 10. It is hidden from screen readers.

## Questions about the text (nothing was changed)

- Graduate students are students too, so both choices can seem to fit them: "Students only" and "Graduate students, postdocs, faculty and staff". Should the first say "Undergraduates", or may graduate students also take the full course?
- The button "Enroll in D2L" does not say who it is for, while the second says "the shorter version". Should the first say "Enroll in the full course"?

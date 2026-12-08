# AI Documentation Log — Little Leaf Rescue Capstone

## AI tool disclosure

**Tool used:** ChatGPT (OpenAI).  
**Google Gemini was not used.** The assignment describes Option 3 as using Google Gemini prompts and manual refinement. I have not selected Option 3 as approved until my instructor confirms that ChatGPT is acceptable instead of Gemini. I will not describe ChatGPT work as Gemini work.

## Exact student prompts available in this conversation

The following are the exact short requests visible in the project conversation. The full assignment brief was also pasted into the chat.

1. “can u  help me o do it”
2. “yes pleqsae helpe me”
3. “are u sure i cna usse that one”
4. “okay now do everytinhg”

The student also supplied the full assignment requirements for a three-page professional website, including connected pages, responsive layouts, semantic HTML, images with alt text, a YouTube embed and link, WCAG AA contrast, GitHub Pages publishing, and an AI log.

**Prompt accuracy note:** This log records the prompts that are available in the conversation. It does not invent additional prompts or claim that Gemini was used.

## What the AI helped create or revise

- Continued the existing Little Leaf Rescue fictional small-business concept.
- Prepared three connected pages: Home (`index.html`), Plant Care (`plant-care.html`), and About (`contact.html`).
- Prepared shared responsive styling in `styles.css`.
- Kept the original custom plant illustration and existing plant photos.
- Added beginner plant-care information, descriptive image alt text, and a YouTube iframe with a descriptive title plus a separate text link.
- Added this documentation log and a draft submission reflection.
- Revised the navigation so all three pages use the same four links and the current page is identified with `aria-current`.
- Darkened small text and the green heading accent after checking contrast values in the stylesheet.

## Problems found and corrections

| Problem found | Correction made |
|---|---|
| The navigation did not match on all three pages. The homepage had a different set of links and labels. | Updated all three pages to use Home, Plant Care, About, and Rescue menu in the same order. The active page now has `aria-current="page"`. |
| Some small text colors were slightly below the 4.5:1 WCAG AA target, and one large heading accent was slightly below 3:1 on its background. | Darkened the shared muted text color, tiny hero caption, handwritten-style story text, card paragraph text, image-note label color, and heading accent. |
| The site still needs a real browser/device check before submission. | This is still pending; do not mark it as passed until it has been completed. |

## Contrast checks performed on the stylesheet

The following foreground/background combinations were checked after the CSS changes:

- Muted text `#56665b` on the cream background `#f6f4e9`: **5.52:1**.
- Muted text `#56665b` on the pale green background `#edf0df`: **5.26:1**.
- Card paragraph text `#46564a` on the peach card `#f3c6a8`: **5.00:1**.
- Green heading accent `#728650` on the pale green background `#edf0df`: **3.46:1**.
- Small hero caption `#56665b` on the pale green artwork background `#e7ebd5`: **5.00:1**.
- Handwritten-style story text `#566b43` on the paper background `#fffdf5`: **5.76:1**.
- Card paragraph text `#46564a` on the lavender `#dcd5ed`, blue `#c8dce0`, and light-green `#dce8a8` cards: **5.49:1**, **5.49:1**, and **6.00:1**, respectively.

These calculations cover the listed combinations only; they are not a full automated accessibility audit of every element.

## Source-level checks completed

A source review confirmed that each page has exactly one `h1`, each page has the same four navigation links, each page identifies its current navigation item with `aria-current="page"`, all eight image elements across the site include alt text, the Plant Care page has an iframe title and a separate YouTube text link, the pages have no duplicate IDs, and the same-page fragment links point to IDs that exist. The stylesheet includes phone/tablet breakpoints and a reduced-motion preference. These are code checks, not a substitute for opening and testing the published site in a browser.

## Student review and testing still required

The student should read the wording, review the code, and personally complete the browser checks below. Do not change Pending to Passed until the test is actually completed.

| Test | Result | Notes |
|---|---|---|
| Public access in a private/incognito window | Pending | Open the published URL after GitHub Pages finishes deploying. |
| All three pages load | Pending | Open Home, Plant Care, and About. |
| Navigation links on every page | Source reviewed; browser test pending | Click all four navigation links on all three pages. |
| Phone layout | Pending | Test at a narrow phone width and save a screenshot. |
| Tablet layout | Pending | Test at a tablet width and save a screenshot. |
| Desktop layout | Pending | Test at a desktop width and save a screenshot. |
| Images and alt text | Source reviewed; browser test pending | Confirm all photos load and descriptions are appropriate. |
| YouTube embed and text link | Source reviewed; browser test pending | Confirm the player loads and the text link opens YouTube. |
| Keyboard navigation | Pending | Use Tab and Enter; confirm the visible focus indicator is easy to see. |
| Full WCAG AA review | Partial contrast checks only | Check every text/background combination and focus state with an accessibility checker. |
| Horizontal scrolling | Pending | Check a narrow viewport. |
| Published URL in a private window | Pending | Confirm the latest GitHub Pages version appears. |

## Student contribution and next steps

The student chose to continue with Little Leaf Rescue and keep the existing visual direction, illustration, and plant photos. The student should personally review all three pages, make any additional corrections, test the site at the required widths, and capture the three screenshots. The student should also ask the instructor whether ChatGPT is acceptable for the AI-assisted option because the assignment specifically names Google Gemini.

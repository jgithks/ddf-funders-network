# AI statement

## What software tools did you use?

- **Claude** (Anthropic), working in the Claude app with file and shell tools, to plan, write, run and test the code.
- **Claude's built-in browser**, to read the reference visualization and its prompts page, and to upload the files to GitHub.
- **D3.js v7**, for the force-directed network, zoom and layout (loaded from the cdnjs CDN).
- **Playwright with headless Google Chrome**, to test the page at desktop and phone size and take screenshots.
- **Instrument Sans and Instrument Serif** (Google Fonts), for type.
- **GitHub and GitHub Pages**, to store and host the site.

## What are some key prompts?

All 23 prompts, in order, with what Claude did for each, are on the page `how-claude-built-this.html`. The ones that most shaped the usability of the page:

- **Prompt 9:** "When I click a funder, show its details in a panel on the right ... Make each program in that list clickable, and add a Back button that says where it goes."
- **Prompt 11:** "Show a tooltip when I hover a dot or a line to DDF, but not on lines between two non-DDF funders."
- **Prompt 13:** "On my phone the graph is tiny and the labels are hard to read. Make the graph taller on small screens and the labels larger."
- **Prompt 14:** "On mobile, when I tap a dot nothing seems to happen because the details open below the graph. Scroll to the details panel automatically, or show them as a bottom sheet."
- **Prompt 15:** "A first-time visitor may not know the dots are clickable. Add a short hint near the graph, and a pointer cursor and subtle glow on hover."
- **Prompt 16:** "Labels overlap in dense clusters like Mosaic and the Tribal Nations pledge. Show names only for the larger dots by default, and reveal the rest when I zoom in or hover."
- **Prompt 18:** "The year slider is unclear. Label it 'Programs started by [year]', and when I press Play, start with a visible first program instead of a nearly empty graph."
- **Prompt 19:** "The area chips and the Grant program dropdown overlap and confuse me. Show which filter is active and add a 'Clear filters' button."

How the work was ordered: prompts 1 to 12 describe the first version of the site, which Claude built in one pass using the dataset from the reference visualization. Prompts 13 to 20 were applied afterward as separate usability changes. Prompts 21 to 23 cover publishing and documentation.

## How did you verify accuracy and usability?

**Accuracy**

- The starting dataset (13 programs, 81 funders, endowments, websites) came from the reference visualization. I did not research it from scratch.
- Claude read the primary sources for four of the 13 programs: Humanity AI, Tribal Nations Conservation Pledge, OPT-In for Families, and the COVID-19 Fund to Retain Clinical Scientists. Funder lists, amounts and dates matched.
- Two descriptions were not supported by the sources and were corrected: a "five-year" term on the Tribal Nations pledge, and a "first round" label on the COVID-19 fund.
- **Not verified:** the other nine programs, all endowment figures, most funder website links, and the four program-area names against the DDF website. The Mosaic and Artist Relief funder lists are full rosters of larger funds, not only DDF partners. See `VERIFICATION.md`.

**Usability**

- Claude ran the page in headless Chrome at desktop size and at a 390 by 844 phone size, and read screenshots of both. The checks covered the starting counts (80 funders, 13 programs), the hint, label counts (15 by default, all 81 when zoomed in), the hover label, clicking a dot, clicking empty space to clear the highlight, the dropdown, Clear filters, Play, zoom, the programs search, and tapping a dot on a phone-sized screen. There were no console errors.
- Screenshots showed problems in the first version (a half-empty canvas, a black focus box on clicked dots, buttons covering the graph on a phone). Claude fixed them. A later screenshot showed empty space under the graph and dots too small to tap on a phone, which led to a shorter phone layout and larger dots.
- After publishing, Claude opened the live GitHub Pages site in a browser and checked that it loads with no console errors.
- **Not done:** testing on a real phone or touch screen, with a screen reader, or with other people. The phone checks used a browser emulating a phone, which does not show how it feels on a real device.

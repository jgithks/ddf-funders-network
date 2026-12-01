# AI statement

## What software tools did you use?

- **Claude** (Anthropic), working in the Claude app with file and shell tools, to plan, write, run and test the code.
- **Claude's built-in browser**, to read the reference visualization and its prompts page.
- **D3.js v7**, for the force-directed network, zoom and layout (loaded from the cdnjs CDN).
- **Playwright with headless Google Chrome**, to test the page and take screenshots.
- **Instrument Sans and Instrument Serif** (Google Fonts), for type.
- **GitHub Pages**, to host the site.

## What are some key prompts?

The full list is on the page `how-claude-built-this.html`. In order:

1. "Use Claude Code to create this interactive visualization: [reference link] ... demonstrate that you used the prompts to guide the AI to make the interactive design as intuitive and easy to use as possible."
2. "Try and open them here." (after Claude reported it could not read the reference pages automatically)
3. Answers to Claude's questions: topic is the same DDF funder data, and delivery is a GitHub Pages repo.

> TODO before submitting: add your own follow-up prompts here and on the "How Claude built this" page. Good candidates are the usability changes you ask for after you try the page yourself (for example label sizes, hover behavior, what a first-time visitor sees). I only listed prompts that were actually typed.

## How did you verify accuracy and usability?

**Accuracy**

- The starting dataset (13 programs, 81 funders, endowments, websites) came from the course's reference visualization. I did not research it from scratch.
- Claude read the primary sources for four of the 13 programs: Humanity AI, Tribal Nations Conservation Pledge, OPT-In for Families, and the COVID-19 Fund to Retain Clinical Scientists. Funder lists, amounts and dates matched.
- Two descriptions were not supported by the sources and were corrected: a "five-year" term on the Tribal Nations pledge, and a "first round" label on the COVID-19 fund.
- **Not verified:** the other nine programs, all endowment figures, and most funder website links. The Mosaic and Artist Relief funder lists are full rosters of larger funds, not only DDF partners. See `VERIFICATION.md`.

**Usability**

- Claude ran the page in headless Chrome and checked: the starting counts (80 funders, 13 programs), clicking a funder, moving from a funder to a program and back, Reset clearing the highlight, the program dropdown, the area filter, the year slider (4 programs by 2020), the funder search, Play, the hover tooltip, and no sideways scroll on a phone-sized screen.
- Screenshots showed three problems in the first version (a half-empty canvas, a black focus box, buttons covering the graph on mobile). All three were fixed and re-tested.
- **Not done:** testing on a real touch screen, with a screen reader, or with other people. Before submitting, try the page yourself on your phone and ask someone who has not seen it to find one funder and one program.

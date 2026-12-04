# Accessibility

I want everyone preparing for GH-200 to be able to read and get around these notes, including people who use a keyboard
instead of a mouse, a screen reader, screen magnification, high zoom or any other assistive technology. This statement
covers what the site does today, how it was last checked, where it still falls short, and how to tell me about a
barrier.

> [!NOTE]
> **Target: [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/).** This is the goal that guides the work, not a claim of
> conformance. I check the site against it myself, as described under [Latest Check](#-latest-check). No third party has
> audited it.

---

## ✅ What's in Place

- **Keyboard:** every link and control works from the keyboard and shows a clear focus outline. A **Skip to content**
  link comes first on every page. When the navigation drawer opens, focus moves into it, and when it closes, focus goes
  back to the menu button. **Esc** closes both the drawer and search. Code blocks, job logs, and any table or diagram
  that scrolls sideways can take keyboard focus, so you can scroll them with the arrow keys.
- **Search:** open it with **Ctrl+K** (**Cmd+K** on a Mac) or **/**. It uses a native dialog, and the number of
  results is announced as you type. The arrow keys move through the results while focus stays in the search box.
- **Screen readers:** each page declares its language and uses landmarks for the header, navigation, main content and
  footer. The sidebar, the breadcrumb, the **On this page** outline, the previous/next links and the floating **Home**
  and **Back to top** buttons all sit in labelled regions. The sidebar marks the page you're on, icon-only buttons have
  text labels, and the copy button on a workflow file announces when the copy has worked. Headings follow in order
  without skipping levels.
- **Images, diagrams and logs:** every image has alt text. Each diagram sits in a figure with a caption that sums up
  what it shows, and a screen reader announces that caption as the diagram's name. With JavaScript off, you see the
  diagram's text definition instead of an empty box. Code blocks and job logs are named regions, such as
  "Code: .github/workflows/ci.yml", and log groups fold with native disclosure controls.
- **Colour and contrast:** all text, including code highlighting, job logs and search highlights, meets the WCAG AA
  contrast ratio of 4.5:1 in both the light and dark themes. Links in running text are underlined. Callouts carry an
  icon and a title, and each run status has its own icon shape, so colour is never the only signal. The site follows
  your operating system's light or dark setting until you choose a theme yourself.
- **Motion:** if your device asks for reduced motion, the background stops moving, the falling code is removed, and
  animations and smooth scrolling are turned off.
- **Zoom and small screens:** the layout reflows down to 320 pixels wide (the equivalent of 400% zoom) without the page
  scrolling sideways. The sidebar folds to an icon rail and then to a drawer, and **On this page** folds into a card
  under the page title.
- **Print:** printing leaves out the header, navigation and footer, and prints the notes on a white background.

## 🔍 Latest Check

**December 4, 2026.** I checked all nine pages in both themes with [axe-core](https://github.com/dequelabs/axe-core)
4.14.1, against the WCAG 2.0, 2.1 and 2.2 Level A and AA rules and axe's best-practice rules. Each page ran at desktop
width (1,280 pixels) and at 320 pixels, loaded fresh in each theme, after every diagram had rendered. I also scanned:

- each page with every log group, step and outline card open, and with **Home** and **Back to top** showing
- each page with the sidebar folded to its icon rail
- the open navigation drawer
- the search dialog with results showing and one selected

Axe can't measure some text, so I measured it separately: the gradient title on the home page, including the
background glow behind it, the log line numbers, the button tooltips, the diagram labels and the search highlights. By
hand, I also checked:

- the Tab order, the focus outline on every control and the search box, and tabbing backwards from the top of a page
- that nothing hidden can take focus
- reflow at 320 pixels, and keyboard access to everything that scrolls sideways
- diagram and table markup, alt text and heading levels

The first pass, on the live site, found these WCAG failures:

- **Contrast (1.4.3):** the sidebar group labels, code highlighting, the home page labels, the footer's maintainer
  badge and star prompt, the disclaimer, the "Correct" labels, file locations, warnings and line numbers in job logs,
  and search highlights. These ran from 2.7:1 to 4.47:1, some in each theme.
- **Use of colour (1.4.1):** links in running text stood out by colour alone.
- **Keyboard (2.1.1):** tables and diagrams that scroll sideways on a phone couldn't take keyboard focus.
- **Name, role and value (4.1.2):** each search result put a link inside a list option, and the options had no names.
- **Label in name (2.5.3):** the search close button showed "Esc" but was named "Close search".
- **Focus visible (2.4.7):** the search box had no focus indicator.

It also found best-practice issues: footer headings that skipped levels, comparison tables with an empty corner
header, floating buttons outside any landmark, and code blocks and diagrams without names.

All of them were fixed. A re-check of the same pages, themes, widths and states found no violations, and every
measured text now reaches at least 4.5:1, or 3:1 for large text.

Automated tools catch only part of what matters, so treat this as a self-assessment, not a guarantee.

## 💻 Supported Environments

The site is built for current versions of Microsoft Edge, Google Chrome, Mozilla Firefox and Apple Safari, on desktop
and mobile. If something doesn't work with NVDA, JAWS, Narrator, VoiceOver, TalkBack or another assistive technology,
treat it as a bug and report it.

## ⚠️ Known Limitations

- **Not yet tested by a screen-reader user.** The checks above are automated or done by keyboard. Nobody has yet worked
  through the notes with NVDA, JAWS or VoiceOver.
- **No automated check runs when the site is built,** so a later change could introduce a problem that stays until the
  next manual check.
- **Diagrams are drawn as images.** A screen reader gets each diagram's name from its caption, plus the explanation in
  the text around it, but it may not be able to follow a run graph or flowchart box by box.
- **Wide tables, code and logs scroll sideways** on narrow screens rather than wrapping, as they do on GitHub. You can
  scroll them with the keyboard, but it can still be awkward with a screen magnifier.
- **English only.** The notes follow the English version of the exam and GitHub's English documentation.

## 🐞 Reporting a Barrier

If something gets in your way, please
[open an issue](https://github.com/marcogrimaldi29/gh-200-study-notes/issues/new?template=ISSUE_TEMPLATE.md), choose
**Site bug**, and start the title with **"Accessibility:"**.

It helps to include:

- What you were trying to do, and what got in the way
- A link to the page or section
- Your device, operating system and browser
- Any assistive technology you use, with its version if you know it
- A screenshot or recording, only if you're comfortable sharing one

You never need to share anything about your own functional diversity, only what went wrong. If you can't use GitHub,
send me a private message on [LinkedIn](https://www.linkedin.com/in/marco-grimaldi29/) instead, starting it with
**"Accessibility: GH-200 Study Notes"**.

## 🔄 What Happens Next

Barriers that stop you reading or moving around the notes come first, ahead of other site bugs and content
suggestions. I maintain the site on my own, so fixes are best effort, as the
[contributing guide](https://github.com/marcogrimaldi29/gh-200-study-notes/blob/main/.github/CONTRIBUTING.md) explains.
If a fix will take a while, I'll suggest a workaround on the issue where there is one.

---

*Last reviewed: December 4, 2026.*

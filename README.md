# Lemmafour

Lemmafour typesets Markdown with LaTeX math, tables and code into print-quality,
accessible PDFs: worksheets and quizzes with answer keys, reports, papers, lecture notes,
resumes and letters. Ask Claude for a document as a PDF and Lemmafour sets it with real
math typography, tagged for screen readers.

This plugin has two parts:

- **The Lemmafour connector:** its `render_pdf` tool shows the PDF in the chat with a
  button to save it, and `validate_accessibility` checks a document against PDF/UA-1.
- **The `lemmafour-publish` skill:** how to write Markdown that renders right (math,
  questions and answer keys, layout options, accessibility). It is instructions only, and
  runs no code on your computer.

## Use it

Ask for what you need, for example: "Make a one-page fractions worksheet with an answer
key at the end", or "Turn these notes into a two-column handout as a PDF". Claude writes
the Markdown and Lemmafour makes the PDF. Ask for changes and Claude makes a new version.

Free templates and layout options work without an account. Some templates, themes and the
accessible and archival PDF profiles need a Lemmafour Day Pass or Pro plan: the preview
is free, and the connector asks you to sign in to Lemmafour when you save the PDF. Plans:
https://lemmafour.com/pricing

## Data

- **What is sent:** the Markdown document Claude writes, the layout options, and any
  images the document uses, to Lemmafour's server through the connector. Nothing else is
  read or sent.
- **What is kept:** nothing. Documents and PDFs are processed in memory and never stored.
  Lemmafour logs only metadata, such as the template, page count and error codes.
- **Accounts:** signing in (for a plan's features) uses Lemmafour's own sign-in page in
  your browser.
- **Saving the PDF:** in chats that take no files from tools, the PDF comes as a Lemmafour
  page that carries the document inside it; that page has Lemmafour make the PDF on your
  device and stores nothing.

Privacy policy: https://lemmafour.com/privacy#ai-assistants · Terms:
https://lemmafour.com/terms · Help: https://lemmafour.com/contact

## Add it

- **Claude on the web, Claude Desktop and Cowork:** Customize, then Plugins, then find Lemmafour in
  Discover, and connect the Lemmafour connector from the plugin's Connectors tab.
- **Claude Code:** find Lemmafour in the plugin manager.

## License

MIT, as the LICENSE file says. The license covers the files in this plugin; the Lemmafour
service has its own terms.

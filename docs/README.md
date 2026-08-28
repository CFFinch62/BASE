# Docs

Anything you put in this folder is reference material your project can pull
up **inside the IDE** instead of switching to a browser or another app.

## How it works
- Browse to this folder in the file browser (left-hand pane) and double-click
  a file — supported types (`.md`, `.txt`, `.html`/`.htm`) open in the
  **documentation pane** on the right instead of an editor tab.
- The pane is tabbed, so you can have several reference docs open side by
  side, and it stays full height regardless of where the console is docked.
- Toggle the pane's visibility from **View → Toggle Documentation**.

## What to stage here
- API references, language cheat-sheets, style guides
- Design notes, architecture diagrams (as HTML/images), onboarding guides
- Anything a teammate — or a student, if this is a teaching IDE fork — should
  be able to glance at without leaving the editor

## Markdown features
This viewer supports standard Markdown: **bold**, *italic*, `inline code`,
lists, and links.

- [Plain text example](example.txt)
- [HTML example](example.html)

```python
# fenced code blocks render too
def hello():
    print("Hello from the docs pane!")
```

> Links between docs in this same folder resolve in place; anything else
> (an `http://` or `https://` link) opens in your system browser.

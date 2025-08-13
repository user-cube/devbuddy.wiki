## Notes

DevBuddy includes a lightweight Notes system to capture ideas, snippets, and documentation alongside your daily workflow.

### Highlights

- Multiple notebooks to organize your notes
- Markdown-friendly editor (plain text with support for pasted media)
- Tags and quick filtering (OR/AND modes)
- Recent note auto-restore per notebook
- Local assets handling for pasted images/videos

### Getting started

1. Open Notes from the sidebar or press the Notes card in Home
2. Create a notebook (e.g., “Knowledge”, “Runbooks”, “Snippets”)
3. Create your first note and start writing

### Notebooks

- Each notebook groups a set of notes
- The app remembers the last opened notebook and last opened note
- You can create multiple notebooks with a name, color, and emoji icon

### Tags and search

- Add any number of tags to a note
- Filter mode can be OR (default) or AND
- Search looks in title, content, and tags

### Pasting images and videos

- When you paste an image/video into the editor, DevBuddy stores the asset locally under `~/.devbuddy/notes/` and inserts a reference
- Large local files are converted to data URLs in the renderer for safe display

### Keyboard tips

- Enter in the tag input adds the current tag
- The editor restores the caret after snippet insertions

### Where data is stored

- Notes and notebooks are saved in `~/.devbuddy/notes/`
- Assets pasted or imported for a notebook are stored in its subfolder

### Home metrics

- The Home page shows a Notes summary card (total notes and notebooks)
- Clicking the card navigates directly to Notes



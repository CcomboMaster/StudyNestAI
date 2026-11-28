# StudyNest MVP

A mobile-first study workspace for Grade 11 students. It keeps assignments, homework, and personal study notes together in one calm, easy-to-use app.

## Run it

1. Download or unzip the project.
2. Open `index.html` in a modern browser.
3. Tasks, notes, and the selected theme are saved in that browser using `localStorage`.

The starter task list is sample content to make the dashboard easier to preview. You can mark those tasks done or replace them with your own.

## What's included

- Add an Assignment or Homework with a title, subject, and due date.
- Due list sorted by nearest deadline.
- Overdue tasks and tasks due within 48 hours are highlighted in red.
- Mark tasks complete or move them back to active.
- Filter tasks by Assignment or Homework, including the dashboard due list and full task list.
- Filter tasks by subject and view tasks grouped by subject.
- Delete completed tasks individually or clear all completed tasks at once (with confirmation).
- Create, edit, search, filter, and delete personal notes.
- Analyse an individual note with the AI action on its note card.
- Choose from 12 themes: 6 distinct light palettes (Calm Green, Ocean Blue, Lavender, Sunset Coral, Rose Garden, and Golden Hour) and 6 dark palettes (Midnight Forest, Deep Ocean, Purple Dusk, Burgundy Night, Graphite, and True Black). Your choice is remembered in the browser.
- Ask Study AI screen with prompt suggestions for topic explanations.

## AI connections

The browser interface is ready to connect to a secure backend. The preview does not include a live AI service yet.

### Topic explanations

The app sends a `POST` request to `/api/explain` with:

```json
{
  "subject": "Physics",
  "question": "Explain Newton's second law with an example.",
  "grade": "11"
}
```

Your backend should return:

```json
{
  "explanation": "A clear, age-appropriate explanation..."
}
```

### Notes analysis

When a student presses **Analyse with AI** on a note, the app sends that note to `/api/analyze-notes` with:

```json
{
  "title": "Laws of motion — quick revision",
  "subject": "Physics",
  "notes": "The student's note content...",
  "grade": "11"
}
```

Your backend should return:

```json
{
  "analysis": "A useful analysis with key ideas, gaps, corrections, and revision suggestions..."
}
```

Keep any AI provider key on the server, never in `index.html` or browser JavaScript. The note content is stored locally and is only sent to the AI endpoint when the student explicitly chooses to analyse it. For a real multi-user release, add sign-in and a database; this prototype stores data only in the current browser.

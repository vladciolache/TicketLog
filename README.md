# Ticket Log

A personal IT asset ticket tracker that runs in one HTML file. It needs no installation, no internet and no account: open `TicketLog.html` in Microsoft Edge or Chrome.

Une application de suivi de tickets d'actifs informatiques dans un seul fichier HTML. Rien à installer, pas besoin d'internet ni de compte : ouvrir `TicketLog.html` dans Microsoft Edge ou Chrome.

## Features / Fonctions

- Tickets: create, edit, complete in one click, search, filter, sort, overdue tickets (over 7 days) in red
- Dashboard: completed tickets per month, by request type and by asset type
- Notes: personal notes with search and pinning
- Templates: ready-made tickets (Evergreening, Departure, New employee…)
- Excel import that adapts to any column layout (English or French headers, CSV or XLSX), and Excel export
- Automatic saving to a folder you choose, a Save button (Ctrl+S) and a daily backup kept for 30 days
- English / French, dark / light theme

## Installation (first time / première fois)

1. Create a folder, ideally on OneDrive, e.g. `Ticket Log`, and put `TicketLog.html` in it.
   Créer un dossier, idéalement sur OneDrive (ex. `Ticket Log`), et y mettre `TicketLog.html`.
2. Double-click `TicketLog.html` to open it in Edge.
3. Click **Choose save folder** and pick that same folder. Allow access when Edge asks.
4. Optional: **Import Excel** to bring in an existing ticket list.
5. Press **Ctrl+D** to bookmark it.

## Every day / Chaque jour

Open the bookmark. If Edge shows **Reconnect folder**, click it and allow access (a browser security step).

## Updating the app / Mettre à jour l'app

1. Replace `TicketLog.html` in your folder with the new version, keeping the same name.
2. Press **Ctrl+F5** in Edge.
3. Check the version number at the bottom of the page.

Your data is never touched by an update: it lives in separate files.

## Where the data lives / Où sont les données

```
Ticket Log/
├── TicketLog.html          ← the app
├── TicketLog-data.json     ← your tickets, notes and templates
└── Backups/                ← one copy per day, last 30 days
```

Your data files stay on your own computer or OneDrive. They are not part of this repository and must never be committed (see `.gitignore`).

Vos données restent sur votre ordinateur ou votre OneDrive. Elles ne font pas partie de ce dépôt et ne doivent jamais y être ajoutées (voir `.gitignore`).

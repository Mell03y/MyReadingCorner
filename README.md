# My Reading Corner

A Turkish-language digital reading journal for organizing a personal library, tracking reading progress, and keeping monthly and yearly reading reflections.

## Features

- Add, edit, and delete books.
- Open an individual evaluation view for each book and record ratings.
- Keep favorites and memorable quotations.
- Browse books in a visual bookshelf.
- Track daily pages read in a monthly tracker.
- Write monthly reading reviews.
- Nominate and select a yearly “Best Book”.
- Export reading data as a JSON backup.
- Sign in and synchronize account data through Supabase.

## Technology

- HTML
- CSS
- JavaScript (ES modules)
- Supabase JavaScript client for authentication and cloud data

## Run locally

This is a browser-based application.

1. Clone the repository:
   ```bash
   git clone https://github.com/Mell03y/MyReadingCorner.git
   cd MyReadingCorner
   ```
2. Start a local static web server from the project directory. For example, with Python:
   ```bash
   python -m http.server 8000
   ```
3. Open `http://localhost:8000` in your browser.

The application uses a configured Supabase project for authentication and cloud storage. A local server alone does not create a Supabase backend; access depends on the project's Supabase configuration and database policies.

## Data and security notes

- Use Supabase Row Level Security (RLS) policies so each signed-in user can access only their own records.
- Never place a Supabase service-role key or other privileged secret in browser-side code.
- The Export action creates a JSON backup that can be kept separately.

## Repository

[Open the source code](https://github.com/Mell03y/MyReadingCorner)

## Future improvements

- Add screenshots and a short walkthrough.
- Document the Supabase database schema and required RLS policies.
- Add automated tests for book management and reading-tracker flows.

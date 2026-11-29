# AUB Archives Request Assistant (INFO 200 prototype)

Prototype of the AI-powered process assistant from our INFO 200 project on the
AUB Archives & Special Collections researcher access process.

A researcher types a request in plain language. The assistant:

1. Reads the request (researcher type, residency, topic, dates, visit timing)
2. Searches the integrated archival database (sample data in `sample_archive_db.csv`)
3. Routes it: digital delivery, reading-room booking, or a one-time manual search by staff
4. Drafts staff actions. Protection Office clearance and handling decisions stay with authorized staff.

## Run it

Open `index.html` in any browser. It needs no install, login or API key, and works offline
(fonts fall back if there is no internet).

### Put it online with GitHub Pages

Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, folder `/ (root)` → Save.
After about a minute it is live at `https://<your-username>.github.io/<repo-name>/`.

## Demo requests

- I am a second-year AUB student looking for pictures taken on campus in 1980.
- I'm an external PhD researcher based in Paris. I need Daniel Bliss's correspondence from 1866–1870 and I'd like to visit next month.
- I'm a faculty member researching AUB alumni letters from the 1960s.

## Notes

- The database is sample data built by our team, modeled on AUB's collections.
- In this prototype, request understanding uses keyword and pattern matching in the browser.
  In the full solution, this step would be an AI language model connected to the request
  portal (see `AI_assistant_instructions.txt` for the LLM version used with ChatGPT/Claude).

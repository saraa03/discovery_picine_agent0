# Agentic 0x0 — Hello, World!

## Folder structure

This package contains `ex00` through `ex03`, with cumulative `SKILLS.md` files as required by the project brief.

## Before running API exercises

1. Open `agent0/.env.example` and copy it to a new file named `.env` in the `agent0` folder.
2. Put your newly generated Groq key after `GROQ_API_KEY=`. Never share or submit `.env`.
3. Run EX02 from its folder: `python article.py`.
4. Run EX03 from its folder: `python article.py`. EX03 makes exactly two API calls.
5. Open the regenerated `index.html` in a browser.

The supplied `index.html` pages contain edited preview drafts so the work can be reviewed without making API calls. Running the scripts replaces those previews with actual Groq responses.

**Security:** No API key is included in this package. If a real key was included in an earlier shared ZIP, revoke it in the Groq console and create a new one.

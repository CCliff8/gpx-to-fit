# GPX to FIT converter

Python script that batch converts `.gpx` activities into `.fit.gz`.

## Layout
- `convert_gpx_to_fit.py`: the script

## Run
- Python 3.9+, `pip install gpxpy fit-tool`
- `python3 convert_gpx_to_fit.py "input_folder" "output_folder"`

## Rules
- Activity files are personal data: do not commit them

See `README.md` for details.

## Sessions
- At start, read `STATE.md`.
- After each significant task, and on `end-sesh`, rewrite `STATE.md`: the whole current state, not a log.
- For a non-trivial feature, write a spec first (`write-feature-spec`, saved in `specs/`) and code only after approval.
- If an idea is approved but not built now, add it to `BACKLOG.md` (template in `myskills/templates/`). Before building a backlog item, check its status, the commits (`git log --grep <ID>`) and the code. When done, set it to `fatta` and put the ID in the commit message.

## Checks
Run before saying a task is done: `python3 -c "import ast;ast.parse(open('convert_gpx_to_fit.py').read())"`; lint: `ruff check --no-cache --select F,E9 convert_gpx_to_fit.py`.

## Safety
- Never force-push.
- Never delete anything outside this project.
- Never commit or print secrets (`.env`, tokens, credential files, personal data).

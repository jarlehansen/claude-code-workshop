# /present

Manage the workshop presentation: start the dev server or generate PDF output.

## Usage

```
/present [day1|day2|condensed] [--pdf]
```

## Arguments

- `day1` — Target Day 1 slides (`day1-introduction.md`)
- `day2` — Target Day 2 slides (`day2-workshop.md`)
- `condensed` — Target the condensed combined workshop slides (`condensed-workshop.md`)
- `--pdf` — Generate PDF output instead of starting the dev server

If no arguments are provided, ask the user to choose.

## Behavior

### Starting the dev server (no `--pdf` flag)

Run the dev server which serves all slides with live reloading:

```bash
npm run dev
```

Note: The dev server serves **all** slides regardless of which target is selected (`day1`, `day2`, or `condensed`). The target argument is not needed when starting the server — inform the user that all slides are available at http://localhost:8080 and point them to the specific file for the requested target:

- `day1` → http://localhost:8080/day1-introduction.md
- `day2` → http://localhost:8080/day2-workshop.md
- `condensed` → http://localhost:8080/condensed-workshop.md

### Generating a PDF

When `--pdf` is specified, run the corresponding build script:

- `day1 --pdf` → `npm run build:day1:pdf`
- `day2 --pdf` → `npm run build:day2:pdf`
- `condensed --pdf` → `npm run build:condensed:pdf`

After generating, tell the user the output file path:
- Day 1: `pdf/day1-introduction.pdf`
- Day 2: `pdf/day2-workshop.pdf`
- Condensed: `pdf/condensed-workshop.pdf`

## Examples

```
/present                       # Ask user to choose target and action
/present day1                  # Start dev server (mention day1 is accessible)
/present day2                  # Start dev server (mention day2 is accessible)
/present condensed             # Start dev server (mention condensed is accessible)
/present day1 --pdf            # Generate PDF for Day 1
/present day2 --pdf            # Generate PDF for Day 2
/present condensed --pdf       # Generate PDF for the condensed workshop
```

## Instructions

1. Parse the arguments from `$ARGS`.
2. If no arguments are given, ask: "Which target? (day1/day2/condensed) And do you want to start the dev server or generate a PDF?"
3. If the target is missing but `--pdf` is present, ask which target.
4. Execute the appropriate npm command using the Bash tool.
5. Report the result to the user.

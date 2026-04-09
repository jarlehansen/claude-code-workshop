# /present

Manage the workshop presentation: start the dev server or generate PDF output.

## Usage

```
/present [day1|day2] [--pdf]
```

## Arguments

- `day1` — Target Day 1 slides (`day1-introduction.md`)
- `day2` — Target Day 2 slides (`day2-workshop.md`)
- `--pdf` — Generate PDF output instead of starting the dev server

If no arguments are provided, ask the user to choose.

## Behavior

### Starting the dev server (no `--pdf` flag)

Run the dev server which serves all slides with live reloading:

```bash
npm run dev
```

Note: The dev server serves **all** slides regardless of which day is selected. The `day` argument is not needed when starting the server — inform the user that all slides are available at http://localhost:8080 and they can navigate to the specific day's file from there.

### Generating a PDF

When `--pdf` is specified, run the corresponding build script:

- `day1 --pdf` → `npm run build:day1:pdf`
- `day2 --pdf` → `npm run build:day2:pdf`

After generating, tell the user the output file path:
- Day 1: `pdf/day1-introduction.pdf`
- Day 2: `pdf/day2-workshop.pdf`

## Examples

```
/present                  # Ask user to choose day and action
/present day1             # Start dev server (mention day1 is accessible)
/present day2 --pdf       # Generate PDF for Day 2
/present day1 --pdf       # Generate PDF for Day 1
```

## Instructions

1. Parse the arguments from `$ARGS`.
2. If no arguments are given, ask: "Which day? (day1/day2) And do you want to start the dev server or generate a PDF?"
3. If day is missing but `--pdf` is present, ask which day.
4. Execute the appropriate npm command using the Bash tool.
5. Report the result to the user.

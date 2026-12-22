# Newsletter Sign-up Form with Success Message

An interactive newsletter sign-up card built for the
[Frontend Mentor](https://www.frontendmentor.io?ref=challenge)
"Newsletter sign-up form with success message" challenge. Unlike the
pure-CSS cards, this one has real form validation in vanilla JavaScript.

## What it does

- Sign-up view: "Stay Updated!" heading, three benefit rows with list icons,
  an illustration, and an email form (`novalidate`, so validation is custom).
- Live validation: typing checks the address against
  `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`; an invalid address shows
  "enter a valid email" and a red input border, cleared after a few seconds.
- On a valid submit, the form view is hidden and a success panel appears:
  "Thanks for subscribing!" with the entered email echoed into the message.
- "Dismiss message" swaps back to the sign-up view.
- No data is sent anywhere — there is no backend or network call;
  the confirmation email mentioned in the copy is part of the challenge design.

## Interaction flow

```mermaid
flowchart TD
    A[Sign-up view] --> B[User types email]
    B --> C{Regex valid?}
    C -->|No| D[Error text + red border]
    C -->|Yes| E[Clear error]
    A --> F[Submit clicked]
    F --> G{Regex valid?}
    G -->|No| D
    G -->|Yes| H[Hide form, show success panel with email]
    H --> I[Dismiss message]
    I --> A
```

## Tech stack

- HTML5 form semantics (`label`, `input type="email"`)
- CSS3: custom properties (Tomato, Dark Slate Grey, Charcoal Grey, Grey),
  flexbox benefit rows, class-based show/hide (`.hidden`, `.success-container`)
- Vanilla JavaScript: event listeners, regex validation, `classList` toggling
- Local assets: Roboto font files and SVGs under `assets/`

## Responsive behaviour

- Mobile-first: illustration on top, content below, max width `428px`.
- At `min-width: 600px` the layout becomes a flex row (content left,
  illustration right via `order`), the desktop illustration is swapped in
  with CSS `content: url(...)`, and the success panel is centred.

## Project structure

```text
.
├── index.html            # sign-up + success sections
├── style.css             # layout, states, breakpoint
├── index.js              # validation + view toggling
├── style-guide.md        # challenge colours and typography
├── assets/
│   ├── fonts/            # Roboto Regular/Bold + licence
│   └── images/           # illustrations, icons, favicon
├── README-template.md    # original Frontend Mentor template
└── README.md
```

## How to run

No build step or dependencies.

```bash
# Option 1: open the file directly
open index.html        # macOS; use xdg-open on Linux / start on Windows

# Option 2: serve it locally (recommended)
python3 -m http.server 8000
# then visit http://localhost:8000
```

## What I practised

- Validating an email field with a regular expression on `input` and on submit.
- Swapping whole views by adding/removing CSS classes.
- Echoing user input into a confirmation message.
- Reordering flex children and swapping images at a breakpoint.

## Attribution

Challenge by [Frontend Mentor](https://www.frontendmentor.io?ref=challenge). Coded by Lupo Oluwatobi.
The newsletter sign-up form design, copy, and starter assets come from that challenge; the HTML/CSS in this repo is my solution.

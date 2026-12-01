# Calculator

A simple calculator web app built with HTML, CSS and JavaScript.

## Features
- Digits, decimal point, double zero, and the operators +, -, x and ÷
- Percent, clear (C) and delete (Del) keys
- Dark and light themes from a settings menu, remembered in the browser (localStorage)

## Screens

### Light theme
![Light theme](screenshots/01-light.png)

The calculator on first load. The display is empty and the keypad has digits, 00, a decimal point, the operators %, ÷, x, - and +, plus C (clear), Del (delete) and the orange = key. The gear icon in the top corner opens the settings.

### Typing an expression
![Typing an expression](screenshots/02-expression.png)

Keys add to the top line of the display. Here 12x5 has been typed. Operators are blocked when they would follow another operator, and + x ÷ % cannot start an expression.

### Result
![Result](screenshots/03-result.png)

Pressing = evaluates the expression and shows the result (60) on the display.

### Settings menu
![Settings menu](screenshots/04-settings.png)

The gear icon opens a small Mood panel with a moon and a sun button. The x button closes it.

### Dark theme
![Dark theme](screenshots/05-dark.png)

The moon button switches to the dark theme. The choice is saved in the browser (localStorage) and applied on the next visit.

### Mobile layout
![Mobile layout](screenshots/06-mobile.png)

The calculator on a narrow phone-sized screen (390 px wide).

## Run locally
Open `index.html` in a browser. No build step or dependencies.

## Built with
HTML, CSS, JavaScript, Font Awesome icons.

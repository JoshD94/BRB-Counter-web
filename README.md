# BRB Counter

Check whether your Cornell Big Red Bucks spending is on pace for the semester.

**Live:** [brbcounter.com](https://www.brbcounter.com)

![BRB Counter showing semester progress, BRBs used and projected spending](docs/screenshots/calculator.webp)

## Features

- Enter your starting and current BRB balance and get an answer in one click
- Compares how much of the semester has passed with how much of your BRBs you've used
- Projects the weekly and daily amount you can spend to finish the semester at zero
- Tells you plainly whether you're over-spending, under-spending or right on pace
- No sign-up, no tracking of your balance: everything is calculated in your browser

There is also an Android version: [BRB-Counter](https://github.com/JoshD94/BRB-Counter).

## Tech stack

- HTML, CSS and vanilla JavaScript
- Hosted on Vercel

## Run locally

```bash
git clone https://github.com/JoshD94/BRB-Counter-web.git
cd "BRB-Counter-web/BRB counter"
python3 -m http.server 8000
```

Then open http://localhost:8000.

Semester start and end dates live at the top of `calculate()` in `BRB counter/js/javascript.js`; update them each semester.

## License

[MIT](LICENSE)

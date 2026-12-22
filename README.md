# we-just-met

A web page that shows what any website can tell about you.

You open it and it reads back your city, your network, your laptop, your battery level and the languages you speak. Then it predicts how those details could be used on you, like showing you a pricier hotel because you're on a Mac.

**→ https://www.joudbitar.com/wejustmet**

![the predictions section, with one explanation open](docs/predictions.jpg)

## How it works

- You open the page, and it asks your browser what it will share without a permission prompt.
- Your IP address gets looked up for a city and a network name. On a college network it can name the college.
- If the network belongs to a VPN or a hosting company, it tells you it noticed, and points out that your clock still gives away your time zone.
- Each line has a "Show how" that explains where the fact came from and links to the source.
- The predictions come from simple rules. An unplugged battery brings up what Uber learned about low batteries and surge pricing.
- It shows what the privacy law lets you ask for where you seem to live, with 12 places covered so far.
- At the bottom it draws the path your pointer took and shows which line you spent longest near.
- If you come back, it says so.

## Run it locally

```bash
git clone https://github.com/joudbitar/we-just-met.git
cd we-just-met
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening the file directly mostly works, but browsers hide a few things from pages that aren't on localhost or https.

## How it's built

It's one HTML file with the CSS and JavaScript inside, about 70 KB, with no dependencies. I built it with Claude Code.

- The location lookup is the only request the page makes. It goes to [ipwho.is](https://ipwho.is), because a static page can't see its own visitor's IP address.
- Installed apps are guessed from fonts. The page draws a word in Calibri, measures the width, and compares it to the fallback font.
- The MacBook model is matched from the screen size, since browsers only report "Mac".
- The ad blocker test adds an empty box named like an ad and checks whether something hid it.
- Every explanation needs a source, mostly web standards, studies and first-hand reports. I cut the predictions I couldn't find one for.

## What it doesn't do

- It can't see your history or cookies from other sites. Browsers block that.
- It doesn't send me what it finds. The visit counter stays in your browser and there's a button to delete it.
- The predictions are guesses and some will be wrong. Several of the pricing stories behind them are from 2012 to 2016.
- Safari and Firefox share less than Chrome, so you'll see fewer lines there.

## License

MIT.

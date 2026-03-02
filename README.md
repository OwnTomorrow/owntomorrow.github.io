# OWN TOMORROW — Career Strategy Coaching

Professional, conversion-ready site for career coaching: positioning, direction, and interview readiness in an AI-powered economy.

## Run locally

Open `index.html` in a browser, or use a simple server:

```bash
# Python
python3 -m http.server 8000

# Node (npx)
npx serve .
```

Then visit `http://localhost:8000`.

## Structure

- **index.html** — All sections: hero, about (with photo), framework, who it’s for, conversation CTA, booking slots, FAQs, assessment placeholder, footer.
- **styles.css** — Dark theme, Cormorant Garamond + DM Sans, accent gold, responsive layout.
- **main.js** — Mobile menu and scroll behavior.
- **assets/deepika-profile.png** — Coach profile photo (right side in About).

## Booking

The “Book Your Slot” section links to **owntomorrow.deepika@gmail.com** for discovery calls and scheduling. You can later replace the mailto links with a Calendly or other booking embed if you prefer.

## Customization

- **Calendly**: Add an iframe or link in the `#book` section.
- **Assessment**: Replace the “Coming soon” copy in `#assessment` with your assessment tool or link.
- **Fonts**: Loaded from Google Fonts; edit the `<link>` in `index.html` if you change typefaces.

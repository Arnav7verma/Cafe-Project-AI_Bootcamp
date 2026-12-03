# Brew Haven Cafe

A responsive, multi-page cafe website for Brew Haven Cafe in Dehradun. The site presents the cafe's menu, story, gallery, customer reviews, contact details, opening hours, and a mail-based enquiry form.

## Pages

- `index.html` - Home page with featured drinks, cafe highlights, reviews, and visit information
- `menu.html` - Full menu organized into coffee, desserts, sandwiches, and cold beverages
- `about.html` - Cafe history, mission, vision, and team
- `gallery.html` - Image gallery of the cafe, drinks, food, and guests
- `contact.html` - Contact information, opening hours, location details, and enquiry form

## Features

- Responsive desktop and mobile layouts
- Mobile navigation menu with keyboard support
- Smooth in-page anchor navigation
- Reduced-motion support
- Accessible skip link and labeled navigation controls
- Contact form validation
- Email enquiry handoff through the visitor's mail application
- Guided cafe assistant with visit-time and budget-based menu suggestions
- Menu ordering form with a WhatsApp order-message handoff
- Dynamic copyright year
- Google Fonts and Unsplash-hosted imagery

## Technologies

- HTML5
- CSS3
- JavaScript

This project has no framework or build-tool dependencies.

## Getting Started

### Open directly

Open `index.html` in a web browser.

### Run a local server

From the project directory, use Python's built-in HTTP server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project Structure

```text
.
|-- index.html
|-- menu.html
|-- about.html
|-- gallery.html
|-- contact.html
|-- style.css
|-- script.js
`-- README.md
```

## Contact Details

The sample website currently lists:

- Email: `hello@brewhavencafe.com`
- Phone: `+91 98765 43210`
- Address: `123 Coffee Street, Downtown District, Dehradun`
- Hours: `7:00 AM - 10:00 PM, daily`

Replace these placeholder details with the cafe's real information before production use.

## Notes

Most visual images are loaded from Unsplash and require an internet connection. Google Fonts are also loaded remotely. The contact form does not send data to a server; it opens the visitor's email application with the completed fields. The cafe guide uses the menu and opening hours in the site to make suggestions; it does not use a live AI service or live crowd data. Orders are prepared as WhatsApp messages to +91 93364 26624, and the customer must send the message in WhatsApp. Automatic order notifications or confirmations require a backend integration.

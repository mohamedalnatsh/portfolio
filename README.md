# Mohamed Abdalnabi (AL-Natsha) | Portfolio

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Font Awesome](https://img.shields.io/badge/Font%20Awesome-528DD7?style=flat-square&logo=fontawesome&logoColor=white) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white) ![Live Demo](https://img.shields.io/badge/Live%20Demo-2F855A?style=flat-square&logo=githubpages&logoColor=white)

🌐 [العربية](README.ar.md)

The source of my personal portfolio: a static multi-page site with a built-in English/Arabic switch and a serverless contact form.

✉️ [mohamed.alnatsh@gmail.com](mailto:mohamed.alnatsh@gmail.com) · 🌐 [Live site](https://mohamedalnatsh.github.io/portfolio/)

**[Open the live demo](https://mohamedalnatsh.github.io/portfolio/)**

---

## Overview

Four static pages, no framework and no build step. The site presents who I am, the projects I have shipped and a way to get in touch. `script.js` carries the whole English/Arabic dictionary plus the language toggle, the contact form logic, the country dial-code list and the small UI behaviours, and `contact-worker.js` is the Cloudflare Worker that receives contact submissions and sends the email, so no mail address or API key sits in the page.

## Features

- **Bilingual UI**, a single `data-i18n` dictionary in `script.js`, English and Arabic, with the choice remembered in `localStorage` under `lang` and RTL handling for Arabic.
- **Serverless contact form**, the form posts JSON to a Cloudflare Worker (`contact-worker.js`) that validates the payload, applies CORS and sends the message; the page never exposes a mail account.
- **Country dial codes**, a searchable country list with the matching dial code for the contact form.
- **Client-side validation** with inline error messages, plus an HTML-escaped render of user input.
- **Small production details**, active nav highlighting, auto-updating copyright year, custom 404 page, `robots.txt`, `sitemap.xml` and a favicon.

## Tech Stack

| Area | Stack |
| :--- | :--- |
| Markup | HTML5 |
| Styling | CSS3 |
| Logic | Vanilla JavaScript (ES6+) |
| Icons | Font Awesome 6.5.2 via CDN |
| Backend | Cloudflare Workers (contact form) |
| Hosting | GitHub Pages |

## Getting Started

No build step and no dependencies. Clone the repository:

```bash
git clone https://github.com/mohamedalnatsh/portfolio.git
cd portfolio
```

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

The site works without the Worker; only the contact form needs one deployed:

1. Create a Cloudflare Worker and paste `contact-worker.js`.
2. Set the recipient and provider credentials in the Worker's environment variables.
3. Point the form's endpoint in `script.js` at your Worker URL.

## Notes

The images under `public/images/` are project thumbnails used by the projects page.

## Project Structure

```text
portfolio/
├── index.html          # home: intro, about, skills, featured work
├── projects.html       # project list
├── contact.html        # contact form
├── 404.html
├── script.js           # i18n dictionary, language toggle, form logic, UI helpers
├── contact-worker.js   # Cloudflare Worker that receives form submissions
├── style.css
├── public/images/      # project thumbnails
├── favicon.svg
├── robots.txt
└── sitemap.xml
```

## Author

**Mohamed Abdalnabi (AL-Natsha)**, front-end and software developer.

- GitHub: [@mohamedalnatsh](https://github.com/mohamedalnatsh)
- Portfolio: [mohamedalnatsh.github.io/portfolio](https://mohamedalnatsh.github.io/portfolio/)
- Email: [mohamed.alnatsh@gmail.com](mailto:mohamed.alnatsh@gmail.com)

## License

No license file is included in this repository. Ask the author before reusing the code.

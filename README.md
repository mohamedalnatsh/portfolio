[العربية](./README.ar.md)

# Mohamed S. R. Abdalnabi (AL-Natsha) — Personal Portfolio (`portfolio`)

![HTML5](https://img.shields.io/badge/HTML5-Bilingual%20EN%2FAR-E34F26?logo=html5&logoColor=fff)
![CSS3](https://img.shields.io/badge/CSS3-Responsive%20RTL%2FLTR-1572B6?logo=css3&logoColor=fff)
![Vanilla JS](https://img.shields.io/badge/JavaScript-Zero%20Frameworks-F7DF1E?logo=javascript&logoColor=000)
![Cloudflare Worker](https://img.shields.io/badge/Contact-Cloudflare%20Worker-F38020?logo=cloudflare&logoColor=fff)

**Live Site:** [https://mohamedalnatsh.github.io/portfolio/](https://mohamedalnatsh.github.io/portfolio/)

The personal portfolio of **Mohamed S. R. Abdalnabi (AL-Natsha)**—a self-taught software and front-end developer and Tawjihi (12th grade, scientific stream, graduating 2027) student in Gaza, Palestine. The site is designed for **freelance clients**, **technical reviewers**, and **scholarship selection committees** to inspect his deployed web applications, automation bots, academic standing (`94.3%` Grade 11 average), and CV in one place.

---

## Page Map & Bilingual Behaviour

- **EN / AR Direction Toggle:** An interface toggle in the navigation switches copy between English and Arabic and flips page direction between `ltr` and `rtl`.
- **`index.html`:** Main profile overview, academic background (Tawjihi scientific stream), technical skills, volunteering summary, project highlights, and a **Download CV** action.
- **`projects.html`:** Full project showcase organized into sections with a featured **Sawaed** card at the top.
- **`contact.html`:** Inquiry form connected to a separate Cloudflare Worker endpoint.
- **`404.html`:** Custom static fallback page for unmatched routes on GitHub Pages.

---

## Projects Page & CV Download

- **Featured Sawaed Card & Sectioned Grid:** `projects.html` leads with a featured card for **Sawaed** (his Palestinian Tawjihi study-materials PWA) followed by sectioned project cards with screenshots and stack summaries.
- **Full-Width Preview CTA:** Every project card's primary call to action is a full-width **Preview** button featuring an eye icon and a centered label, linking directly to the live demo or repository.
- **CV Download:** The **Download CV** button serves `Mohamed_Abdalnabi_CV.pdf` directly from the static site.

---

## Contact Form & Cloudflare Worker (`contact-worker.js`)

Because GitHub Pages serves static assets only, `contact.html` posts form submissions to a separately deployed **Cloudflare Worker** endpoint outside the static site. `contact-worker.js` contains the Worker source stored in this repository: it runs at Cloudflare's edge, handles CORS headers and request validation, and forwards/processes contact messages without exposing any private tokens or mail credentials in client-side JavaScript.

---

## Running Locally

Serve the repository over a local HTTP server:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000/](http://localhost:8000/) in your browser. All static pages, the EN/AR switch, project previews, and the CV download work offline/locally; submitting `contact.html` requires network access to the deployed Cloudflare Worker endpoint.

---

## File Map

```text
.
├── index.html                  # Home overview, profile, skills, and Download CV button
├── projects.html               # Featured Sawaed card and sectioned project cards
├── contact.html                # Contact form wired to the external Cloudflare Worker endpoint
├── 404.html                    # Custom GitHub Pages 404 fallback page
├── style.css                   # Responsive LTR/RTL stylesheet and full-width card Preview button styles
├── script.js                   # Bilingual EN/AR toggle, direction switching, and UI interactions
├── Mohamed_Abdalnabi_CV.pdf    # Downloadable CV PDF
├── contact-worker.js           # Cloudflare Worker script for handling contact form requests (deployed externally)
├── sitemap.xml                 # XML sitemap for search engines
├── robots.txt                  # Crawler directives
├── favicon.svg                 # Vector browser favicon
├── apple-touch-icon.png        # iOS / iPadOS home-screen icon
├── icon-32.png                 # 32x32 icon
├── icon-64.png                 # 64x64 icon
├── icon-128.png                # 128x128 icon
└── icon-512.png                # 512x512 icon
```

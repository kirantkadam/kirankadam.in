# kirankadam.in

Personal website of Kiran Kadam, IT hardware and network engineer. Practical IT for schools, colleges and small offices in India.

## Stack

- HTML5
- CSS3 (custom design system, no frameworks)
- Vanilla JavaScript (no React, Vue, Angular, etc.)

## Project Structure

```
kirankadam.in/
├── index.html
├── about.html
├── blog.html
├── contact.html
├── privacy.html
├── 404.html
├── robots.txt
├── sitemap.xml
├── css/
│   └── style.css
├── js/
│   └── script.js
├── images/
├── assets/
└── posts/
```

## Features

- Mobile-first, fully responsive layout
- Dark mode toggle with persistence
- Sticky navigation with mobile hamburger menu
- Scroll animations, back-to-top button
- SEO meta tags, Open Graph, Twitter Cards
- JSON-LD structured data (Person, WebSite, Blog, Article)
- Accessible semantic HTML with skip links and ARIA labels
- Reusable header/footer rendered via JavaScript
- Blog search and topic filter (`/blog.html?category=windows`, `/blog.html?q=ai`)

## Editing the Site

- **Email, WhatsApp, LinkedIn, YouTube:** fill in `SITE` at the top of `js/script.js`. Empty items stay hidden.
- **Hidden sections:** search the HTML for `HIDDEN` and remove the comment marks to show them.
- **Google Analytics:** search for `G-XXXXXXXXXX` in every page's `<head>`.
- **New article:** add the page to `posts/`, a card to `blog.html` (with `data-category`), and an entry to `sitemap.xml`.

## Local Preview

Serve the folder locally (the menu links need a server, so opening the file directly is not enough):

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

This site is designed to be deployed on Vercel from a GitHub repository.

1. Push this folder to a new GitHub repository.
2. Import the repository in [Vercel](https://vercel.com).
3. Keep the default settings (Static framework, output directory `./`).
4. Add the custom domain `kirankadam.in` in Vercel and update DNS at Hiox India as instructed.

## Author

Kiran Kadam

# Riverbend College: static website (placeholder content)

## Structure
index, about, courses, admissions, campus, news, gallery, contact (.html) · css/styles.css · js/data.js (all content) · js/app.js (header, footer, page rendering)

## Run locally
Open `index.html` in a browser, or run `python3 -m http.server 8000` in this folder and visit http://localhost:8000.

## Customize
Edit `js/data.js` for names, courses, news, fees, contact details. Replace the SVG placeholder images in `js/app.js` (`img()`) with `<img src="images/your-photo.jpg" alt="...">`. Update `<title>`/meta tags in each page. Replace the map iframe in the contact page. The contact form is frontend-only; connect Formspree or Netlify Forms to receive messages.

## Deploy
- GitHub Pages: push to a repo, Settings > Pages > deploy from main branch, root folder.
- Netlify: drag the folder onto app.netlify.com/drop.
- Vercel: `npx vercel` in this folder, framework "Other".

## Note
Page content is rendered by JavaScript for easy editing. For best SEO, pre-render the text into HTML before launch.

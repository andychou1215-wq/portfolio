Yu-Siang Chou — Software Engineering Portfolio

GETTING STARTED
1. Extract the ZIP and keep all files together in the portfolio-website folder.
2. Open index.html in your browser.
3. Edit the HTML and CSS files with VS Code or another text editor.
4. Save and refresh your browser; use Ctrl+F5 if styles appear unchanged.

PAGES
index.html    Home introduction, resume link, and project summaries.
about.html    Biography, portrait, and Traveling / Game Design galleries.
projects.html Three project descriptions and GitHub links.
skills.html   Technical skill categories and related project links.
contact.html  Email, phone, and LinkedIn links.

STYLING AND ASSETS
style.css contains all shared and page-specific styles.
Every HTML page references this single stylesheet.
Images and resume.pdf are in the same folder as the HTML files.
When renaming an asset, update all corresponding src or href references.

GALLERIES
Swipe horizontally on touchscreens, use horizontal touchpad scrolling,
or drag the horizontal scrollbar. The focused gallery can also be
scrolled with keyboard arrow keys in supported browsers.
Add photos by adding <img> elements inside the relevant interest-gallery.

PUBLISHING
Upload all files inside portfolio-website to a static web host,
with index.html at the site's document root. Uploading only index.html
will leave the other pages, images, styles, and resume unavailable.
Local edits do not automatically update any previously hosted copy.
No build tools or package installation are required.

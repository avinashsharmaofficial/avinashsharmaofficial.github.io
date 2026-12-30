HOW TO EDIT YOUR PORTFOLIO (no coding knowledge needed)

FIRST
- Unzip the folder before opening anything. Keep all files together.
- To view: double-click index.html.
- To edit: right-click index.html > Open with > Notepad.
- Save (Ctrl+S), then refresh the browser (F5).
- Keep a backup copy of the whole folder before changing things.

GOLDEN RULES
- Change only words between > and <, or inside quotes "...".
- Do not delete < > / " signs.
- If something breaks, press Ctrl+Z or use your backup.
- To find a section, press Ctrl+F and type its tag, e.g. [PROJECTS]

FILES
index.html                  the website
images/                     your photo and project pictures
Avinash_Sharma_Resume.pdf   file given by the resume button

SECTIONS (in page order)
[HEADER]      Job title at top left. The dark mode button works by itself.
[HERO]        Bio, small tags, photo, name, city, buttons.
[NUMBERS]     Stat boxes. A number must start the text, e.g. 25+ or 3L+
[EXPERIENCE]  To add a job, copy one whole <details>...</details>, paste it
              above the first one and change the words. Each point is <li>...</li>
[EDUCATION]   Copy one <div class="t rv">...</div> line to add a course.
[PROJECTS]    To add one, copy a whole <article>...</article>. Put its picture
              in images/ and write that file name in src="images/name.png".
              data-c="py" shows under Python, data-c="ops" under Supply chain.
[WHAT I DO]   Four service boxes.
[SOFTWARE SKILLS]  Copy a <button> line to add a circle. data-i is the text
              shown on tap. Also update the "Show all skills" list below it.
[CONTACT]     LinkedIn/GitHub: change the link inside href="...".
              Phone: change it in 3 places: wa.me/91..., tel:+91..., data-show.
              Email: search  const mail=  and change the address.
[FOOTER]      Your motivation line and the note about AI, at the very bottom.
[BOTTOM MENU] Menu words.

COMMON CHANGES
New photo     Replace images/photo.webp (square picture works best), or add
              photo.jpg to images/ and change src="images/photo.jpg".
New resume    Replace the PDF, keeping exactly the same file name.
Colours       Find :root near the top. --red is the accent colour.
Background    Find BACKGROUND ANIMATION. Lower opacity = fainter.

PUT IT ONLINE (GitHub Pages)
1. Create a repository on your GitHub.
2. Upload index.html, the images folder and the PDF.
3. Settings > Pages > Deploy from a branch > main > Save.
4. Wait a few minutes; GitHub shows your website link there.

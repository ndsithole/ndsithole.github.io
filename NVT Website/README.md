# Nyembani David Sithole — academic website / NEDEL VARSITY TUTORIALS

Static GitHub Pages website. No build system, external fonts, tracking or backend. All internal navigation works when opening index.html locally after extracting the ZIP. Both sample quizzes run in the browser. Version 1.2 adds four subject pages, the public Week 5 sample, and 28 linked ECS4863 lesson pages based on course outline v2.33.

## Preview
Extract the ZIP to a new folder and double-click `index.html`. Alternatively open a terminal in that folder and run `python -m http.server 8000`; visit http://localhost:8000/.

## Publish using the existing GitHub repository
1. Keep the original uploaded ZIP as a backup. Sign in to https://github.com/ndsithole/ndsithole.github.io and confirm the branch and Pages publishing source. This package assumes `main`, `/(root)`; do not select `/docs`.
2. Prefer GitHub Desktop (https://desktop.github.com/): clone the existing repository, copy the *contents* of the extracted ZIP into the cloned repository root (not its enclosing folder), replacing matching files. Include `.nojekyll`. Do not remove `.git` or the Google verification file. Existing unused images/docs can remain initially; they will not be referenced by the new site. Remove them later only after checking that no external link needs them.
3. Review changes, commit, and push to the publishing branch. A safer approach is to make a branch such as `website-revamp`, review locally, then merge into main when satisfied. Alternatively use GitHub's Add file > Upload files in the existing repository, keeping folders intact and ensuring `.nojekyll` is present; create it separately if necessary. Do not upload the ZIP itself as the website.
4. In Settings > Pages, select Deploy from a branch, main, /(root) if that is the intended publishing source. Check the Actions/Pages deployment and open https://ndsithole.github.io/. Verify all navigation on desktop and phone, and the sample quiz. If necessary revert the commit through GitHub Desktop or GitHub.

Official documentation: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## File layout
- `index.html`: personal homepage
- `research/index.html`, `profile/index.html`, `contact/index.html`
- `teaching/index.html`: NVT subject directory
- `teaching/{ecs4862,ecs4863,dsc1630,apm1513,sta1501,sta1502,sta1503,research-report}/index.html`: independent subject pages
- `teaching/ecs4863/quiz/index.html`: public sample quiz (new original demonstration)
- `teaching/ecs4863/files/week05/`: seven supplied public sample resources (five PDFs, Excel data and the interactive quiz); original file contents retained, two duplicate-name suffixes removed.
- `resources/index.html`: public resource directory
- `assets/style.css`: shared colours and design; `assets/favicon.svg`: site icon
- `sitemap.xml`, `robots.txt`, `404.html`, `.nojekyll` and original Google verification file

## Updating material
Create `teaching/ecs4863/files/` (or equivalent subject folder) and copy only approved public files there. Replace the relevant "Not yet published" span in the subject HTML with an anchor such as `<a href="files/public-course-outline.pdf">Download PDF</a>`. Add a concise description, date/version and file type. Update the resources page if helpful. For a new subject, duplicate a subject page in a new folder, change titles/metadata, and add a card to both the teaching and resources pages and an entry to the sitemap. All styles are shared.

Never upload complete private archives, restricted recordings, student information, assessment keys or unapproved third-party content. GitHub Pages is public, and repository history may retain deleted files. Share registered-student materials using restricted Google Drive Viewer access to named email addresses. No login or payment is provided by this static site.

## Review before launch
- Confirm current academic affiliation and PhD status (retained from original and prior context).
- The new email is ndavidsithole@gmail.com. Replace the clearly labelled placeholder cell number on the contact page when ready.
- ECS4863 dates are the planned 2027 programme, not a guarantee of availability. Other subject topics are illustrative, not confirmed official syllabi. Confirm them before adding detailed schedules.
- The seven Week 5 ECS4863 sample files are included as requested, including solutions. Confirm permission for public redistribution of the WAGE1 workbook before deployment. All other private material remains excluded. The original five-question sample quiz is also retained.
- No actual GitHub deployment was performed in preparing this archive.

## ECS4863 weekly lessons
The course index links to week01 through week28. Each has a topic, planned date, navigation and resource area. Only Week 05 contains public files. The other lesson pages intentionally do not expose private material. To add resources later, copy approved files into files/weekXX and edit the corresponding weekXX/index.html. Update the main course page if promoting a public sample. Part V is noted but not published as lesson pages.

# Livestock Vision Workshop (Thailand)

Browser tools for the hands-on workshop on AI and computer vision for precision livestock farming.

Site: https://asheeshkrsharma.github.io/livestock-vision-workshop-thailand/

| Path | What it is |
|---|---|
| `index.html` | Landing page with links to both tools |
| `viewer/offline.html` | The same viewer as one self-contained file (24 MB), test recording included, for offline use |
| `viewer/index.html` | Recordings viewer (loads the Rerun 0.45.0 engine from app.rerun.io, or from the copy in `viewer/engine/` if that host cannot be reached): opens the workshop recordings in `viewer/recordings/` |
| `cloud/index.html` | Word cloud of the notes participants send from the viewer's checklist |
| `summary/index.html` | The room's answers to the four closing questions, for the last slide |
| `slides/index.html` | The workshop deck as a web page (arrow keys, click steps, animations); pictures in `slides/assets/` |
| `feedback/index.html` | A one-box feedback form; `feedback/results/` lists what was sent |
| `config.js` | Address and publishable key of the notes database |
| `enrolment/index.html` | "Who is this cow?" enrolment activity |

Each page is a single self-contained HTML file: it can be opened from the site, or downloaded and opened offline.

Fonts embedded in the pages: Goudy Bookletter 1911 and Fira Code, both under the SIL Open Font License 1.1.

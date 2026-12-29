# Engineering Student — Personal Portfolio

A responsive, single-page personal portfolio starter for an engineering student. It uses a refined dark-first visual style, a light/dark theme switch, CSS-only decorative artwork and simple interactions. The content is intentionally conservative: it presents coursework topics as learning foundations and labels the LLM API gateway rate-limiter project as in progress.

## Features

- Premium, responsive single-page layout for desktop, tablet and mobile.
- Sticky navigation with a collapsible mobile menu.
- Functional light and dark themes.
- Remembers the selected theme in browser storage when available.
- Original CSS-only hero artwork; no image assets required.
- Project card with an expandable project-scope description.
- Smooth anchor navigation and subtle hover transitions.
- Keyboard-visible focus styles and a skip-to-content link.
- Reduced-motion support for visitors who request less animation.
- Semantic HTML and beginner-friendly comments.
- All HTML, CSS and JavaScript are contained in `index.html`.

## Technologies used

- HTML5
- CSS3 (custom properties, grid, flexbox, media queries and animations)
- Vanilla JavaScript
- No frameworks, package manager, build step, backend or external assets.

## Project file structure

```text
engineering-portfolio/
├── index.html
└── README.md
```

There are exactly two project files. The CSS is inside the `<style>` element in the `<head>`, and the JavaScript is inside the `<script>` element before `</body>`.

## Run locally

1. Download or extract the project.
2. Open the project folder.
3. Double-click `index.html`, or right-click it and open it in a modern browser.
4. No installation, server or internet connection is required.

You can also use a local static server if you prefer, but it is not required.

## Customise the website

Open `index.html` in a text editor such as VS Code or Notepad.

### 1. Update your identity

Search for `Engineering Student` and replace the visible display text with your preferred name or professional display name. Update the `ES` initials in the brand mark to match. Edit the page `<title>` and meta description near the top of the file.

### 2. Add your personal information

Edit the text inside the About, Foundations, Projects and Learning sections. Add education, achievements, certifications, activities, career goals or contact details only when you have accurate information to publish.

The starter currently describes coursework topics as areas explored, not as professional expertise. The rate-limiter project is labelled **In progress** and its listed capabilities are framed as project requirements. Update this wording as the implementation progresses.

### 3. Add projects and links

Duplicate the `<article class="project-card">` element for another project. Update its title, description, status and details. Only add GitHub or other links when you have a real public URL. Do not leave `#` or example URLs as fake links.

### 4. Change colours

At the beginning of the `<style>` block, edit the colour variables in `:root`. These define the dark theme. Edit the matching values in `[data-theme="light"]` to customise the light theme.

Useful variables include:

- `--bg`: page background
- `--surface`: card and navigation background
- `--text`: main text colour
- `--muted`: secondary text colour
- `--accent`: highlight colour
- `--line`: border colour
- `--max-width`: content width

### 5. Update navigation

Navigation links use section IDs such as `#about`, `#projects` and `#learning`. If you rename or add a section, update its `id` and the corresponding navigation link so they match.

### 6. Keep it accessible

Use descriptive link text, preserve heading order, check colour contrast and keep keyboard focus indicators visible. Test the page at narrow mobile widths after making layout changes.

## Publish using GitHub Pages

1. Sign in to GitHub and create a new repository.
2. Give the repository a suitable name, for example `my-portfolio`.
3. Upload `index.html` and `README.md` to the repository root.
4. Commit the files to the default branch.
5. Open the repository's **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select the default branch and the `/ (root)` folder, then save.
8. Wait for GitHub Pages to publish the site. The Pages screen will show the genuine website URL when it is ready.

If you use a repository name other than a user-site repository, the published address generally includes the repository name in its path.

## Deploy using Vercel

1. Sign in to Vercel.
2. Import the GitHub repository containing the portfolio, or use Vercel's supported deployment flow to upload the project.
3. Select the repository.
4. For this static HTML project, no framework preset or build command is needed. Leave the build command empty when the setup allows it.
5. Set the output directory to the project root (`.`) if Vercel asks for one.
6. Deploy the project.
7. After deployment completes, use the URL shown by Vercel to open the live website.

No deployment is included with this starter; the public URL is created only after you complete the deployment steps.

## Final notes

- Keep `index.html` and `README.md` at the root of the project.
- Do not add external dependencies unless you intentionally want to change the self-contained design.
- Test theme switching, navigation and mobile layout after editing.

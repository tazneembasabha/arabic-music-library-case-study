# Arabic Music Library - UX/UI Case Study

A standalone, responsive portfolio case study for Arabic Music Library. The page is built with plain HTML, CSS, and JavaScript, so it can be published directly as a static site on Vercel.

## Project Structure

- `index.html` - Case study page content and metadata
- `styles.css` - Responsive visual design and layout
- `script.js` - Scroll reveal animation
- `assets/` - Logos, screenshots, wireframes, heatmaps, and case-study visuals
- `vercel.json` - Static hosting configuration for Vercel

## Deploy on Vercel

1. Create a new GitHub repository and upload this folder.
2. Go to [Vercel](https://vercel.com/) and choose **Add New Project**.
3. Import the repository.
4. Keep the framework preset as **Other**.
5. Leave the build command empty.
6. Leave the output directory empty or set it to `.`.
7. Click **Deploy**.

After deployment, Vercel will provide a public URL that can be shared with recruiters, companies, and portfolio reviewers.

## Local Preview

From this folder, run:

```bash
python3 -m http.server 4175
```

Then open:

```text
http://127.0.0.1:4175/index.html
```

## Publishing Checklist

- The page title and meta description are included.
- All images use relative paths inside `assets/`.
- No local `file://` paths are required.
- Main sections include Overview, Problem, My Role, Process, Research, Wireframes, UI Design, Final Solution, and Outcomes.
- The layout is responsive for desktop, tablet, and mobile.

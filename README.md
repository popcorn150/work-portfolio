# David Damian Portfolio

A clean, responsive portfolio for David Damian's IT support, full-stack engineering, QA, and product work.

## Preview

Run a local static server from this directory:

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Netlify deployment

This repository is ready for Netlify as a static site.

1. Push the repository to GitHub.
2. In Netlify, choose **Add new project** → **Import an existing project**.
3. Select the repository.
4. Use the following settings:
   - Build command: leave empty
   - Publish directory: `.`
5. Deploy the project.

The included `netlify.toml` configures the publish directory and headers.

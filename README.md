# Markanday Eye Care Website

Premium static website for Markanday Eye Care, Rohtak, Haryana.

## Files

- `index.html` - semantic HTML, SEO metadata, schema, all website sections.
- `css/style.css` - responsive design system, layout, components, animations.
- `js/main.js` - header behavior, tabs, sliders, form validation, FAQ, counters.
- `images/` - transparent placeholder WebP files plus image placement instructions for final clinic photography.

## Run Locally

Open `index.html` directly in a browser, or serve the folder with any static web server.

Example:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080/markanday-eye-care/` if serving from the parent workspace.

## Deployment Notes

- Replace the doctor image files in `images/` before launch.
- Update `info@markandayeyecare.com` if the client provides a final email address.
- Connect the appointment and contact forms to a backend or form service before production lead capture.

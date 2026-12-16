# Kim's Schools Website

A responsive, static website for **KEN Kim's Educare Nursery** and **Kim's Primary School (KPS)** in Maseru, Lesotho.

The site gives families a clear way to explore both campuses, learn about admissions and school life, view school resources, contact the administration team, and submit enquiries through Google Forms.

## Campuses

| Campus | Location in project | Overview |
| --- | --- | --- |
| KEN Kim's Educare Nursery | [`KEN Website/index.html`](KEN%20Website/index.html) | Nursery approach, care and learning, daily life, contact details, and admissions information |
| Kim's Primary School | [`KEN Website/kps/index.html`](KEN%20Website/kps/index.html) | School purpose, learning, school life, admissions, and contact information |

The two campuses are connected by a cross-campus navigation link. `site.js` also provides a branded page-transition overlay and a responsive mobile menu.

## Pages

### KEN Kim's Educare Nursery

| Page | File |
| --- | --- |
| Home | [`KEN Website/index.html`](KEN%20Website/index.html) |
| Our approach | [`KEN Website/our-approach.html`](KEN%20Website/our-approach.html) |
| Care and learning | [`KEN Website/care-learning.html`](KEN%20Website/care-learning.html) |
| Life at KEN | [`KEN Website/life-at-ken.html`](KEN%20Website/life-at-ken.html) |
| Contact | [`KEN Website/contact.html`](KEN%20Website/contact.html) |
| Enquiry | [`KEN Website/enquiry.html`](KEN%20Website/enquiry.html) |

### Kim's Primary School

| Page | File |
| --- | --- |
| Home | [`KEN Website/kps/index.html`](KEN%20Website/kps/index.html) |
| Our school | [`KEN Website/kps/our-school.html`](KEN%20Website/kps/our-school.html) |
| Learning | [`KEN Website/kps/learning.html`](KEN%20Website/kps/learning.html) |
| School life | [`KEN Website/kps/school-life.html`](KEN%20Website/kps/school-life.html) |
| Admissions | [`KEN Website/kps/admissions.html`](KEN%20Website/kps/admissions.html) |
| Enquiry | [`KEN Website/kps/enquiry.html`](KEN%20Website/kps/enquiry.html) |
| Contact | [`KEN Website/kps/contact.html`](KEN%20Website/kps/contact.html) |

## Features

- Responsive layouts for desktop, tablet, and mobile devices
- Separate nursery and primary-school visual systems
- Shared JavaScript mobile navigation
- Branded animated transitions between campus pages
- Reduced-motion support
- Semantic landmarks, labelled navigation, and skip links
- Clickable phone, email, and Google Maps links
- Embedded Google Forms for enquiries
- Admissions poster and downloadable 2026 KPS prospectus
- Lazy-loaded gallery and page imagery where appropriate
- Locally hosted fonts and image assets

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Google Forms embedded via `<iframe>`
- No package manager, build step, database, or server-side framework

## Project Structure

```text
kenWebsite/
|-- README.md
`-- KEN Website/
    |-- index.html
    |-- our-approach.html
    |-- care-learning.html
    |-- life-at-ken.html
    |-- contact.html
    |-- enquiry.html
    |-- site.css
    |-- site.js
    |-- fonts/
    |   |-- caveat-latin.woff2
    |   `-- OFL-Caveat.txt
    |-- images/
    |   |-- KEN logo.png
    |   |-- KPS Logo Web.png
    |   |-- Enrollment poster.jpg
    |   |-- KPS Prospectus 2026.pdf
    |   `-- KPS Images/
    `-- kps/
        |-- index.html
        |-- our-school.html
        |-- learning.html
        |-- school-life.html
        |-- admissions.html
        |-- enquiry.html
        |-- contact.html
        `-- kps.css
```

## Run Locally

The site can be opened directly, but an HTTP server is recommended. It ensures relative paths, fonts, images, PDF links, and embedded forms behave consistently.

From the repository root:

```bash
cd "KEN Website"
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

Alternative servers may also be used, such as VS Code Live Server or `npx serve`.

## Enquiry Forms

Both enquiry pages embed the Google Form at:

```text
https://docs.google.com/forms/d/e/1FAIpQLSeLBFwZ0_CO5dB_OKl-eDzs9ZRl-KcpMoXky6vF71zuF9-5bQ/viewform?embedded=true
```

To replace the form, update the `iframe` source in:

- [`KEN Website/enquiry.html`](KEN%20Website/enquiry.html)
- [`KEN Website/kps/enquiry.html`](KEN%20Website/kps/enquiry.html)

Keep the Google Forms embed URL in `src` and the existing descriptive `title` value. The fallback link on the KPS page should also be updated if the form URL changes.

## Updating Content

### Text and navigation

Edit the relevant HTML file directly. Shared nursery navigation is repeated across nursery pages, and shared KPS navigation is repeated across KPS pages. Updates should be applied consistently to every page in the same campus.

### Styles

- Nursery styles: [`KEN Website/site.css`](KEN%20Website/site.css)
- Primary-school styles: [`KEN Website/kps/kps.css`](KEN%20Website/kps/kps.css)

The nursery home page also contains substantial page-specific CSS in its `<style>` block. Keep this in mind when editing the home page; the other nursery pages use `site.css`.

### Images

Place new images under [`KEN Website/images`](KEN%20Website/images) or [`KEN Website/images/KPS Images`](KEN%20Website/images/KPS%20Images). Use URL-encoded paths in HTML and CSS when a filename contains spaces. Prefer optimized WebP, AVIF, or appropriately compressed JPEG/PNG assets for faster loading.

Current KPS image assets include:

- `KPS Logo Web.png`
- `Enrollment poster.jpg`
- `KPS Prospectus 2026.pdf`
- `KPS Images/` gallery photography

### Contact details

The main published contact details are:

- **Phone:** `+266 2232499`
- **Phone:** `+266 58854268`
- **Email:** `kimseducarenursery@gmail.com`
- **KEN address:** 212 Fairway Ave, Maseru, Lesotho
- **KPS address:** 212 Fairview Ave, Maseru, Lesotho

Search for the relevant number, email, or address across the HTML files before changing it to keep all pages in sync.

## Deployment

This repository requires no build command. Upload or publish the contents of `KEN Website/` to any static web host.

For GitHub Pages, configure the Pages source so the deployed site starts in `KEN Website/`. If GitHub Pages serves the repository root instead, move or copy the contents of `KEN Website/` to the repository root, or use a repository/branch layout that has `index.html` at the published root.

Before deployment:

1. Verify both `index.html` entry points.
2. Test every internal link and cross-campus link.
3. Confirm Google Form embeds and fallback links.
4. Open the admissions poster and prospectus.
5. Check desktop and mobile layouts.
6. Test phone, email, and map links.

## Accessibility Notes

- Every page should retain a unique descriptive `<title>`.
- Informative images should include meaningful `alt` text.
- Decorative images should use empty `alt` attributes.
- Interactive controls should maintain visible keyboard focus.
- Navigation menus use `aria-expanded` and `aria-controls`.
- External links should use `target="_blank"` only when appropriate and include `rel="noopener noreferrer"`.
- Test with JavaScript disabled and with `prefers-reduced-motion` enabled.

## Contributing

1. Create a branch for the change.
2. Keep nursery and KPS changes scoped to the appropriate stylesheets and pages.
3. Preserve the existing URL structure unless a redirect is intentionally introduced.
4. Test locally through an HTTP server.
5. Verify that assets are present and paths are correct.
6. Open a pull request with a brief description of changed pages and test steps.

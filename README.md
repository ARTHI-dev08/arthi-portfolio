# Arthi Palaniappan — Portfolio

A responsive, single page personal portfolio built with semantic HTML, CSS, and a small amount of JavaScript. No build step or package installation is required.

## Design system

Warm white surfaces, charcoal type, and a muted green accent give the page an editorial feel. A two-column section grid keeps labels distinct from the content. Project cards pair an interface on the left with the problem, implementation, and technology stack on the right; the layout stacks on narrow screens. Motion is limited to small hover transitions and respects reduced-motion preferences.

## Page map

Hero → About → Experience → Featured Projects → Skills → Currently Learning → Beyond Coding → TCS iON Assessment → Certifications → Contact

## Run locally

Open `index.html` in a browser, or serve the folder with a static web server:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy

Deploy this folder as a static site to GitHub Pages, Netlify, Vercel, or any static host. The résumé PDF must remain at the site root alongside `index.html` for the download links to work.

If a custom domain is added, update the Open Graph image URL as needed and add a canonical URL plus sitemap for that domain.

## Content sources

The portfolio copy is based on the latest resume supplied on December 26, 2026, Arthi's LinkedIn profile and posts, the supplied LabSync repository/archive, and the supplied AWS project report.

- `assets/studentbuilder.png`: screenshot from the local Student App Builder project.
- `assets/labsync-interface.jpg`: screenshot of the interface rendered from the supplied LabSync source archive. Its visible lab states are the app's built-in demo data.
- `assets/aws-ec2-interface.png`: deployed DSU Cafe interface from page 22 of the AWS project report.
- `assets/best-student-award-2025.jpg`: photo from Arthi's LinkedIn award post.
- `assets/tcs-ion-score.png`, `assets/gd-naidu-naljal.png`, `assets/ide-bootcamp-attached.png`, `assets/ide-bootcamp-presentation.png`, `assets/debugging-first-place.png`, `assets/debugging-certificates.png`, `assets/symposium-coordinator-stage.png`, `assets/symposium-coordinator-zerone.png`, `assets/umagine-2026.png`, and `assets/umagine-group.png`: images supplied by Arthi for the Beyond Coding and assessment sections. The related cards link to her LinkedIn posts.
- The DSA tracker visual is an explicitly labelled concept until Arthi provides its real interface.

The Skills map separates work experience, project use, technologies Arthi says she knows, and topics she is exploring. AWS IAM appears in the supplied project report; Amazon S3 does not, so S3 is labelled Familiar. The StudentBuilder description is also checked against Arthi's LinkedIn build post.

The resume and LinkedIn profile give different dates and role descriptions for the Marcello Tech and CodeAlpha internships. This site follows the latest resume until Arthi confirms the correct details. No unverified live demo or credential links were added.

## Verification

Checked the JavaScript syntax, local links and anchors, image paths and alt text, and the desktop and 390px mobile layouts in a browser. The site has no runtime dependencies. The résumé download points to the supplied one-page PDF copied to the site root.

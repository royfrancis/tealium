---
title: "Versions"
date: ""
toc: true
number-sections: false
format: tealium-html
---

## v2.0.0

- 31-Dec-2026
- Colors, fonts, logos and styles now come from the [quarto-brand-tealium](https://github.com/royfrancis/quarto-brand-tealium) extension instead of `assets/css/styles.scss` and `assets/css/slides.scss`
- Pages use the `tealium-html` format instead of `html`, and slides use `tealium-revealjs` instead of `revealjs`
- Added dark mode, with a light and dark switch
- Slides use a letterbox layout with logos in the top corners. This replaces the revealjs-header extension
- Added a slide with a dark background to the demo slides
- Added dark styling to the homepage
- Added light and dark colors to the schedule calendar
- New site footer with links and social icons, using the [footer](https://github.com/royfrancis/quarto-footer) extension
- Added a brand guidelines page
- The logo in the README is now SVG
- Removed styles, logos and favicons that are no longer used

## v1.0.0

- 09-Jan-2026 to 23-Dec-2026
- Quarto 1.8.25 or higher is required
- Extensions are no longer included in the template and are installed separately
- Added the accordion extension and an FAQ page
- Added the leaflet extension, with a map and location details
- Added the toastui extension, with a schedule calendar that reads `schedule.csv`
- Added the collapse-output extension, which replaces the `fold-results` filter
- Added the revealjs-pointer extension, and renamed reveal-logo to revealjs-header
- Split the demo slides into Quarto only and Quarto with R
- Improved the metadata shortcode
- Tables are printed with kable instead of paged
- Updated colors, logo, callouts and code blocks, and added a teal overlay to slide covers
- Improved the homepage layout on different screen sizes, and its images load when needed
- Added Bootstrap examples and improved the usage page
- Schedule times are in Swedish time
- Fixed an error when the output directory is not set

## v0.1.0

- 15-Nov-2025 to 25-Nov-2025
- First commit of the template, with home pages, reports and slides
- Added animated particles to the homepage, using the [particles](https://github.com/royfrancis/quarto-particles) extension
- Updated the slide cover, title banner, homepage images and 404 page

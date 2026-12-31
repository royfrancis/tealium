# tealium <span><a href="https://github.com/royfrancis/tealium"><img src="assets/logos/logo.svg" height="40" align="middle"></a></span> 

[![ci_badge](https://github.com/royfrancis/tealium/workflows/deploy/badge.svg)](https://github.com/royfrancis/tealium/actions?workflow=deploy)  [![linkcheck_badge](https://github.com/royfrancis/tealium/workflows/linkcheck/badge.svg)](https://github.com/royfrancis/tealium/actions?workflow=linkcheck)  

Quarto website template for courses

![Report home](preview-home.webp)

![Report preview](preview-report.webp)

![Slide preview](preview-slide.webp)

For a demo site and usage, see [here](https://royfrancis.github.io/tealium).

## Usage

- Requires Quarto 1.8.25 or higher (enforced by the brand-tealium extension)
- To download and use a starter template, run in the terminal

:exclamation: Demo files are not downloaded

```
quarto use template royfrancis/tealium
```

- Install required extensions

```
quarto add --no-prompt quarto-ext/fontawesome
quarto add --no-prompt royfrancis/quarto-brand-tealium
quarto add --no-prompt royfrancis/quarto-footer
quarto add --no-prompt royfrancis/quarto-revealjs-pointer
quarto add --no-prompt mcanouil/quarto-collapse-output
quarto add --no-prompt royfrancis/quarto-accordion
quarto add --no-prompt royfrancis/quarto-leaflet
quarto add --no-prompt royfrancis/quarto-toastui
quarto add --no-prompt royfrancis/quarto-particles
```

- Render all html files into `docs` directory to make sure everything works as expected

```
quarto render
```

- See more documentation on the [demo site](https://royfrancis.github.io/tealium/home_contents.html) for customization

## Showcase

Here is an example of this template in action:

- [RaukR 2026](https://nbisweden.github.io/raukr-2026/)

## Acknowledgements

- Built using [Quarto](https://quarto.org/)
- Uses the [fontawesome extension](https://github.com/quarto-ext/fontawesome) for icons
- Uses the [collapse-output extension](https://github.com/mcanouil/quarto-collapse-output) for code output folding
- Uses the [brand-tealium](https://github.com/royfrancis/quarto-brand-tealium) extension for colors, fonts and the page and slide formats, and the [revealjs-pointer](https://github.com/royfrancis/quarto-revealjs-pointer) extension for the presenter pointer
- Uses the [accordion](https://github.com/royfrancis/quarto-accordion), [leaflet](https://github.com/royfrancis/quarto-leaflet), [footer](https://github.com/royfrancis/quarto-footer) and [toastui](https://github.com/royfrancis/quarto-toastui) extensions for accordions, maps, site footer and the schedule
- Uses the [particles](https://github.com/royfrancis/quarto-particles) extension for the animation on the homepage

---

2026 • Roy Francis

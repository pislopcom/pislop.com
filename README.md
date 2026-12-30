<img src="img/slop-seal.png" width="130" align="right" alt="PiSlop seal: 100% certified slop, open source">

# pislop.com

The website of PiSlop: one page, `index.html`, with its pictures in `img`. No build step, no dependencies, and nothing is
loaded from other servers. Open the file in a browser to see it.

- Light is a blue sky, dark is outer space. It starts with the one your device uses. The button at the top right goes from Light to Dark to Device.
- "Add more slop" breaks the page in four steps. "Fix the page", OK or Escape repairs it.
- The visit counter and the theme are only kept in the visitor's own browser.
- With reduced motion turned on, the text doesn't scroll, the banners stand still and the glitch doesn't move.

## Publishing
GitHub Pages serves the `main` branch as it is, so a push there puts the site online. `.nojekyll` turns off the build and
`CNAME` holds the domain. GitHub Actions stays off.

## License
[MIT](LICENSE)

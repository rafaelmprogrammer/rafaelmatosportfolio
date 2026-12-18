# Rafael Matos · Portfolio

**Live site:** https://rafaelmprogrammer.github.io/rafaelmatosportfolio/

![Portfolio demo: dark mode, sections, projects, language and theme switch](docs/portfolio-demo.gif)

Portfolio of Rafael Matos, full stack developer (Java and Spring Boot on the back end, React and Next.js on the front end). Bilingual (English and Portuguese), with light and dark themes.

## Featured projects

| Project | What it shows | Links |
|---|---|---|
| **FilmoTokio** | Spring Boot, Spring Security, JWT REST API with Swagger, Spring Batch, MySQL, Docker, 26 tests | [Code and demo](https://github.com/rafaelmprogrammer/filmotokio) |
| **Lord of the Rings Battle** | Java 21, JavaFX, OOP and MVC, 34 tests in GitHub Actions, keyboard-only play | [Code and demo](https://github.com/rafaelmprogrammer/lord-of-the-rings-battle) |
| **Restaurant Website** | React, React Router, i18next, online booking, Lighthouse 98–100 | [Live demo](https://rafaelmprogrammer.github.io/restaurant-website/) · [Code](https://github.com/rafaelmprogrammer/restaurant-website) |

## Built with

HTML5, CSS3, JavaScript, Bootstrap 5, Swiper, Lottie and DOMPurify (translations are loaded from JSON files and sanitised before being shown). All libraries and fonts (Montserrat and Roboto, SIL Open Font License) are served from this site, with no third-party requests.

**Note for future changes:** `assets/vendor/bootstrap.min.css` only keeps the Bootstrap classes this site uses (233 KB → 18 KB). If you add new Bootstrap classes, regenerate it from the full copy in `assets/vendor/bootstrap.full.min.css` (for example with PurgeCSS), or point the pages to the full file. `assets/vendor/lottie.min.js` is the "light" Lottie player (SVG only), which is all the logo animation needs. After each release, change the `?v=` number on the CSS and JS links so visitors get the new files.

## What changed in the December 2026 update

* Content aligned with the CV: back-end focus, education, experience and a photo.
* New "Featured projects" section; the earlier projects moved to "More projects".
* Contact section for recruiters (email, LinkedIn, GitHub and Instagram); the CV in English and Portuguese is in the skills section.
* Faster loading: images converted to WebP with fixed dimensions (page weight went from about 21 MB to under 1 MB), self-hosted fonts and libraries, trimmed Bootstrap CSS and space reserved for every image so nothing jumps while the page loads. PageSpeed Insights: 100 in every category on mobile and desktop.
* Accessibility: WCAG 2.2 target sizes, a high-contrast keyboard focus colour in both themes, labels on the side navigation, the page language follows the selected language, visible keyboard focus and fixed section titles that were not shown.

## Credits

* **Development:** Rafael Matos
* **Web design:** [Viviana Sousa](https://www.instagram.com/design.viviana/)
* **Sculpture images:** Ziga Testen and Design Garage (Figma Community, CC BY 4.0), edited by Viviana Sousa. Full credits are in each image's title.

## License

**All rights reserved.** The code and design are public so they can be viewed and evaluated, but may not be copied, modified or reused without written permission. See [LICENSE](LICENSE). The sculpture images keep their CC BY 4.0 licence.

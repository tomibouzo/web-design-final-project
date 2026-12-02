# Campus Connect

Campus Connect brings campus events, dining information, support services, and Lynchburg weather into one student website. The three-page layout follows the submitted Figma wireframe.

- [GitHub repository](https://github.com/tomibouzo/web-design-final-project)
- [GitHub Pages website](https://tomibouzo.github.io/web-design-final-project/)

The final improvements are merged into `main` and published on GitHub Pages. The deployment workflow completed successfully; the final browser checks listed below remain pending.

## Features and use

| Page | Features |
| --- | --- |
| Home (`index.html`) | Announcements, searchable events, category filters, expandable event details, live Lynchburg weather, and dining/support shortcuts. |
| Dining (`dining.html`) | Sample menus for today and the next two days, breakfast/lunch/dinner selection, menu search, and example dining hours. |
| Campus Support (`support.html`) | Searchable service directory, category filters, department selection, and a demo message-validation form. |

Use the shared navigation to move between pages. Event and service searches ignore case and combine with the selected category; every search word must match. Result counts and no-match messages update as you type. **Clear filters** restores the list and returns focus to search. **View details** expands an event on the same page.

On Dining, choose a date and meal, then search by food, ingredient, or station. **Clear search** keeps the chosen date and meal. For actual ingredients, allergens, and hours, check with university dining staff.

On Campus Support, select a department from its service card or the form. Enter a name, valid email address, subject, and message, then select **Check message**. Required fields reject blank and whitespace-only entries. Length limits are 100 characters for name, 254 for email, 150 for subject, and 2,000 for message.

**Announcements, events, menus, office details, and hours are labeled sample content. The contact form is a demonstration: it does not send messages or store them in local storage.** Entered text stays in the form until the page is closed, reloaded, or changed. Weather uses real API data. Decorative image placeholders remain; no university photographs are included.

## Technologies and files

- Semantic HTML5, custom CSS with responsive media queries, and plain JavaScript.
- Bootstrap 5.3.9, loaded before the custom stylesheet. Official CSS/JS files are bundled locally, with their license notices retained; their hashes match the supplied quick-start downloads.
- Open-Meteo weather API, Fetch API, and initial disabled EmailJS REST setup.
- Git, GitHub, and GitHub Pages. No build system, package installation, or backend is required.

```text
index.html                 Home and weather
dining.html                Sample menu browser
support.html               Directory and demo contact form
css/style.css              Shared custom styles
css/vendor/                Bootstrap CSS and license
js/script.js               Event/service filters and event details
js/dining.js               Sample menus and menu controls
js/weather.js              Weather requests and display
js/contact-config.js       Disabled EmailJS configuration
js/contact.js              Department selection and form validation
js/vendor/                 Bootstrap bundle and license
images/                    Reserved for future image assets
```

## Setup and local preview

```bash
git clone https://github.com/tomibouzo/web-design-final-project.git
cd web-design-final-project
code .
```

Open the repository folder itself in VS Code. Right-click `index.html` and select **Open with Live Server** if that extension is installed. Opening the parent folder instead can display a directory listing; open `web-design-final-project/index.html` to reach Home.

Alternatively, with Python installed, run `python -m http.server 8000` from the repository folder, then visit `http://localhost:8000/`. Stop the server with Ctrl+C. Double-clicking `index.html` also allows a basic file preview. An internet connection is required for weather.

The clone opens the published `main` version, including the merged final improvements. Create a separate branch before making further changes.

## Weather API

`js/weather.js` requests model-based current conditions from [Open-Meteo](https://open-meteo.com/en/docs), selected from the supplied Public APIs list. It uses fixed Lynchburg coordinates (37.41, -79.18), so browser geolocation is not requested. This noncommercial integration requires no API key.

The panel shows Fahrenheit temperature, feels-like temperature, wind in mph, a condition description, and the model timestamp in Lynchburg time. Source credit and the [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/) appear beside the readings. Values are model estimates, with temperatures rounded for display.

Requests have a ten-second timeout and check HTTP status and response data. Loading disables the refresh button to prevent concurrent requests. **Refresh weather** bypasses the browser cache, although the API may return the same model reading. A failed first request shows a message and **Try again**. A failed refresh keeps the last reading visible with a warning to check its timestamp. Busy-service and unavailable-service messages give appropriate retry guidance. Requests never retry automatically or substitute sample readings.

The final scope uses one live weather API. EmailJS remains disabled in `js/contact-config.js` and is not counted as another working integration. Future delivery would require a configured account, email service, templates, and verified recipients. Do not add private keys or passwords to browser files, and verify delivery with a test inbox before enabling it.

## Feedback improvements and checks

The professor requested refinement of functionality, responsive design, and API integration. The peer suggested navigation wrapping on narrow screens and darker contact-field borders.

- [x] Keep mobile navigation wrapping inside the header, with more spacing and at least 44px link tap areas.
- [x] Darken input/select/textarea borders and provide visible focus outlines. Normal borders have 4.65:1 contrast against white.
- [x] Verify real Lynchburg API responses and improve refresh recovery and service-error messages.
- [x] Review the local pages, resource paths, comments, and documentation against the agreed final scope.
- [x] Maintain at least 10 descriptive commits in the project history.
- [x] Push and merge the final improvements and confirm the successful Pages deployment.
- [ ] Complete the final browser checks of the deployed website listed below.

On December 1, 2026, Chrome checks of the layout and contact form passed at seven widths from 320px to 1440px, including keyboard navigation, focus indicators, 200% text on a tablet-sized viewport, and no-JavaScript fallbacks. Without JavaScript, lists and the sample lunch remain visible, weather explains its requirement, and the contact form stays disabled.

The live weather endpoint returned HTTP 200 and real readings. It also returned a browser-accessible CORS header for the Pages origin. Updated weather behavior passed programmatic checks using that response and controlled failures, including timeout/retry and retaining previous readings. Those checks used a DOM stub, not a live browser. Source/resource checks and JavaScript syntax checks passed. The final improvements are now merged and deployed; browser verification of the deployed version remains pending. No emails were sent.

These checks do not establish complete WCAG conformance, physical-phone coverage, or cross-browser certification. [Earlier MVP review notes](docs/mvp-review.md) are a historical record; this README describes the final scope and remaining checks.

## Deployment and final website check

Pages publishes `main` from `/(root)`. The final improvements have been merged and the **pages build and deployment** workflow has completed successfully. For future updates, push a separate review branch when authorized, merge it into `main` while preserving its individual commits, and confirm the new deployment succeeds in GitHub Actions. No build command is needed.

If configuring Pages for the first time, use **Settings > Pages > Build and deployment > Deploy from a branch**, select `main` and `/(root)`, then save. See the [GitHub Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

Before submitting the repository and website links:

1. Open the Pages website and follow Home, Dining, Campus Support, and the Home shortcuts. Reload Dining and Support directly; confirm styles and scripts load under the repository URL.
2. Check desktop, tablet, and phone layouts in the browser's device preview. Confirm navigation wraps when needed and all controls remain usable without horizontal scrolling.
3. Use keyboard Tab and Enter to check the skip link, navigation, event details, filters, and department links.
4. Confirm real weather readings and their timestamp. Try Refresh weather, then test an offline refresh for the warning/retry state and retained timestamp.
5. Try event/service filters, all three meals, a menu search with no results, and a valid demo contact message. Confirm that it explicitly says nothing was sent.

## Future improvements

Replace sample campus information with verified university content, connect a reliable dining-menu source, add approved images with meaningful alt text, enable verified EmailJS delivery, and save favorite events or services.

## Resources

- Supplied Unit 11 wireframe, Unit 12 MVP assignment, Unit 14 final assignment, and Final Project Overview.
- [The Odin Project: HTML Boilerplate](https://www.theodinproject.com/lessons/foundations-html-boilerplate)
- [Bootstrap quick start](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
- [Public APIs list](https://github.com/public-apis/public-apis)
- [Open-Meteo documentation](https://open-meteo.com/en/docs) and [EmailJS REST documentation](https://www.emailjs.com/docs/rest-api/send/)

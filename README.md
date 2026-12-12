# Manchester City Guide

A responsive front-end city guide built for the CPU4104 Web Development assessment using **HTML, CSS and vanilla JavaScript (DOM manipulation only)**. No framework, backend or external JavaScript library is used.

## Project structure

```text
manchester-city-guide/
├── index.html
├── pages/
│   ├── attractions.html
│   ├── favourites.html
│   ├── about.html
│   └── contact.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── media/
├── evidence/
│   └── README-evidence.md
└── README.md
```

## Run the website

1. Download and extract the project folder.
2. Open `index.html` in a modern browser.
3. For a local development server, open the folder in VS Code and use a simple local server if available. No build step is required.

The attraction photographs are loaded from Unsplash over the internet, so an internet connection is needed to display them. The website itself is static and has no server-side processing.

## Main features

- Home page with branding, hero section and featured places.
- Attraction directory with keyword search and category filtering.
- At least six Manchester attractions and places, each with an image, category, area, short description and detail view.
- Add/remove favourites with a dynamically updated count. Favourites use browser `localStorage` on the current device.
- About Manchester page.
- Contact/enquiry form with client-side validation. The demo does not submit data to a server.
- Responsive navigation and mobile-first CSS.
- Semantic HTML, image alternative text, visible focus styles, skip link, reduced-motion support and page metadata.

## Places included

John Rylands Library, Science and Industry Museum, Manchester Art Gallery, Castlefield Urban Heritage Park, Northern Quarter, Manchester Museum, People's History Museum, Heaton Park, Afflecks and Mackie Mayor.

Descriptions are short visitor introductions. Check each venue's official website for current opening times, admission details, access information and temporary closures before visiting.

## Technical notes

- `script.js` stores attraction data in a JavaScript array and creates cards through DOM updates.
- Search and category filters update the displayed list without reloading the page.
- The favourites list is stored in `localStorage`; clearing browser storage removes the saved list.
- The contact form checks required fields, name length, email format and message length. It intentionally does not send an email because the assessment does not require a backend.

## Before submission

- Test all pages and links at mobile, tablet and desktop widths.
- Run Google Lighthouse in Chrome DevTools and save genuine before/after screenshots in `evidence/`. Do not use fabricated scores or screenshots.
- Review image loading and alt text; replace any image that does not match its attraction.
- Check current attraction details and add your own attribution/credits if required by the image provider.
- Upload the complete project to the GitHub classroom/repository specified by your module and submit the presentation recording separately.


### Manchester Museum image credit
The Manchester Museum exterior photograph is by Manchester Museum, sourced from Wikimedia Commons and licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Source: [Wikimedia Commons file page](https://commons.wikimedia.org/wiki/File:Manchester_Museum_exterior_001.jpg).


## Performance and accessibility improvements
- Optimised Unsplash image requests to smaller WebP images.
- Added asynchronous image decoding and intrinsic image dimensions.
- Preloaded the homepage hero image and preconnected to Google Fonts.
- Replaced the render-blocking CSS font import with HTML stylesheet links.
- Improved attraction-area label contrast for WCAG AA text contrast.
- Removed the homepage logo's mismatched accessible name so it matches its visible text.
- Added a lightweight local SVG favicon and a labelled details dialog.

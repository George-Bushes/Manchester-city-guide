# Suggested 8–10 minute presentation guide

Use this as a guide, not a script to read word-for-word. Make sure you can explain the code and demonstrate the site yourself.

## 1. Introduction (about 45 seconds)
- Introduce the project as a Manchester city guide.
- Explain that the target audience is visitors who want a straightforward way to discover attractions and places of interest.
- Mention the visual direction: muted greens, warm neutrals and a restrained editorial style.

## 2. Website structure (about 1 minute)
- Show the project folders: five HTML pages including the home page, one shared CSS file and one JavaScript file.
- Explain that semantic elements such as `header`, `nav`, `main`, `section` and `footer` give the pages a clear structure.
- Point out the shared navigation and footer.

## 3. Design and responsive layout (about 1 minute)
- Show the home page at desktop size and then narrow the browser to a mobile width.
- Explain the mobile-first CSS, Grid/Flexbox layouts and media queries.
- Point out the focus styles, skip link, image alt text and reduced-motion preference.

## 4. Attractions and content (about 1 minute)
- Open Explore and introduce the places selected: John Rylands Library, Science and Industry Museum, Manchester Art Gallery, Castlefield, Northern Quarter, Manchester Museum, People's History Museum, Heaton Park, Afflecks and Mackie Mayor.
- Explain that each card contains a photograph, category, area and concise description.
- Open a View details panel and explain how it reveals more visitor information.

## 5. JavaScript features (about 2 minutes)
- Demonstrate searching by a place name or keyword.
- Demonstrate filtering by category.
- Add a place to favourites and show the count in the navigation.
- Open My Places, remove a saved item and explain that `localStorage` keeps the list on the same browser/device.
- In `script.js`, point out the attraction data array, card rendering function, event delegation and filtering function.

## 6. Contact form (about 1 minute)
- Submit the form empty to show validation.
- Enter an invalid email or short message and show the relevant error.
- Submit valid example data and explain that the form is a front-end demonstration only; it does not send data to a server.

## 7. Testing and accessibility (about 1 minute)
- Show your real Lighthouse report and the screenshots in `evidence/`.
- Explain two improvements you actually made based on your audit. Do not claim an audit result you have not measured.

## 8. Conclusion (about 30 seconds)
- Summarise how the website meets the brief: multiple pages, responsive design, attraction descriptions, search, filtering, favourites and form validation.
- Mention any future improvements, such as live transport links or verified opening-time information.

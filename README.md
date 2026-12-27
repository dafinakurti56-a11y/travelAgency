# NextStop Travel

NextStop Travel is a WEB1 group project for travelers exploring Albania and the Balkans. Visitors can browse six destinations, save their favorites, and fill out a sample request for a personalized travel quote.

## Pages and features

| Page | What visitors can do |
| --- | --- |
| [Home](home.html) | View the rotating travel photos, read traveler reviews, expand FAQ answers, and start a quote request. |
| [About Us](aboutus.html) | Read the agency's story and learn how it approaches small-group travel and local tourism. |
| [Destinations](destinations.html) | Filter by coast, mountains, or city, view saved places, and compare all six destinations in a table. |
| [Ksamil](ksamil.html), [Ulqin](ulqin.html), [Theth](theth.html), [Rugovë](rugove.html), [Prizren](prizren.html), and [Tetovë](tetove.html) | Explore local highlights, enlarge photos, and save or remove a destination. |
| [Contact Us](contact.html) | Find contact details and check a quote request with travel dates and group size. |

## Technologies and implementation

We built the main site with HTML for page structure, CSS for layouts and styling, and JavaScript for interactive features. The site runs in the browser without a backend.

### Home and About Us

On the home page, [home.js](js/home.js) checks that the next photo has loaded before switching slides. The FAQ uses jQuery's `slideToggle()` to open and close each answer. The script also updates the plus or minus icon and the `aria-expanded` attribute so screen readers can announce the current state.

On About Us, [aboutus.js](js/aboutus.js) keeps the agency's story visible until the script finds the controls it needs. It then collapses the story and lets visitors toggle it with **Read our story**.

### Filtering and saving destinations

[destinations.js](js/destinations.js) reads each card's category and hides cards that do not match the selected filter. Visitors can switch categories without reloading the page.

The catalog and individual pages share favorites through `localStorage`. For example, when a visitor saves Ulqin, [destination-favorites.js](js/destination-favorites.js) records the choice under `ulqin-preferuar`. The catalog derives the same key from `ulqin.html` to update the saved count and filter. Choices persist across visits in the same browser.

### Quote form

**Request a Quote** on Home and Destinations links directly to the [quote form](contact.html#quote). Visitors enter their name, email, destination, departure date, and number of travelers. Phone and message are optional.

[contact.js](js/contact.js) sets the earliest departure date to today and checks that the group size is a whole number of at least one. When visitors select **Send request**, errors appear beside the relevant fields and their entries stay in place. A valid request clears the form and displays a confirmation. **The demo does not send requests or make bookings.**

### React recreation

We recreated Contact Us as a [separate React project](react-demo/README.md) using Vite and Material UI. We split the page into four components — `Navbar`, `ContactInfo`, `ContactForm`, and `Footer`. The form uses React state to manage entries and feedback. A timer clears the success message after five seconds.

## Team members and contributions

| Name | GitHub | Contributions |
| --- | --- | --- |
| **Dafina Kurti (Team Lead)** | [@dafinakurti56-a11y](https://github.com/dafinakurti56-a11y) | Project coordination, Contact Us page, quote validation, and React recreation |
| Alina Zulfija | [@AlinaZulfija](https://github.com/AlinaZulfija) | Destination catalog, favorites counter, and saved destinations filter |
| Arijeta Braha | [@Arijeta1](https://github.com/Arijeta1) | Home page, JavaScript interactions, and jQuery FAQ |
| Arjeta Hajra | [@arjetahajra-source](https://github.com/arjetahajra-source) | About Us page, story toggle, and styling |
| Aurora Ahmeti | [@auroraahmet1](https://github.com/auroraahmet1) | Destination detail pages and photo zoom |

## Project tracking

- [TravelAgency WEB1 project board](https://github.com/users/Arijeta1/projects/3)
- [Pull request history](https://github.com/dafinakurti56-a11y/travelAgency/pulls?q=is%3Apr) (open, merged, and closed)

## Browser testing

See the [Chrome and Edge test results](docs/browser-tests.md) for screen sizes, interactions, and test limitations.

## Run the project

### Main website

Open the repository folder in VS Code with the Live Server extension installed. Right-click [home.html](home.html) and choose **Open with Live Server**. No build step is required.

### React demo

With Node.js 22.12+ and npm installed, run these commands from the repository root.

```sh
cd react-demo
npm ci
npm run dev
```

Open the URL printed by Vite. Keep the main website running on port 5500 so links from the demo can open the other pages.

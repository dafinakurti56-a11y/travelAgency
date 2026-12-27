# TravelAgency project context

NextStop Travel is a WEB1 group project for travelers exploring Albania and the Balkans.

## Visitor journey

Visitors can browse destinations, open a destination page or select **Request a Quote** from any main-site page. The link takes them directly to the form at `contact.html#quote`.

## Site pages

| Page | Purpose |
| --- | --- |
| `home.html` | Browse the slideshow, expand reviews and use the jQuery FAQ before requesting a quote. |
| `aboutus.html` | Read how the agency started in Tirana, expand **Read our story** and use **Talk to us** to reach the quote form. Three cards describe local partnerships, groups of up to 14 and responsible travel. |
| `destinations.html` | Filter by category or saved places and compare all six destinations by country, category, and attraction. |
| `ksamil.html`, `theth.html`, `prizren.html`, `ulqin.html`, `rugove.html`, `tetove.html` | Explore highlights, enlarge photos in a dialog and save or remove a destination. |
| `contact.html` | Show contact details and collect trip preferences for a personalized quote. |

The comparison table sits below the cards on Destinations. Filtering the cards keeps all six rows available for comparison. Each destination name links to its detail page.

Favorites are stored in the visitor's browser using `localStorage`. The catalog reads the same keys as the detail pages to show the saved count and filter the cards. The saved view shows an empty state when nothing is saved.

## Quote requests

The form asks for a name, email address, destination, departure date, and number of travelers. Visitors can also add a message and a phone number with 7 to 15 digits and an optional leading +. **Send request** validates the details locally. Invalid entries stay available for correction. On success, the form resets and shows a confirmation. The demo does not send requests.

The main site runs in the browser with static files and client-side data. Accounts, bookings, and live weather are outside the first version.

## React exercise

The [separate Vite project](../react-demo/README.md) recreates Contact Us with React and Material UI. `App` combines `Navbar`, `ContactInfo`, `ContactForm` and `Footer`. The form manages input and feedback with React state and clears the success message after five seconds.

# TravelAgency project context

NextStop Travel is a WEB1 group project for travelers exploring Albania and the Balkans.

## Visitor journey

Visitors can browse destinations, open a destination page, or select **Request a Quote** from Home or Destinations. The link takes them directly to the form at `contact.html#quote`.

## Site pages

| Page | Purpose |
| --- | --- |
| `home.html` | Introduce the agency and link to destinations and quote requests. |
| `destinations.html` | Filter by category or saved places and compare all six destinations by country, category, and attraction. |
| Destination pages such as `ksamil.html` | Show highlights and activities for a selected destination. |
| `contact.html` | Show contact details and collect trip preferences for a personalized quote. |

The comparison table sits below the cards on Destinations. Filtering the cards keeps all six rows available for comparison. Each destination name links to its detail page.

## Quote requests

The form asks for a name, email address, destination, departure date, and number of travelers. Visitors can also add a message and a phone number with 7 to 15 digits and an optional leading +. **Send request** validates the details locally. Invalid entries stay available for correction. On success, the form resets and shows a confirmation. The demo does not send requests.

The main site runs in the browser with static files and client-side data. Accounts, bookings, and live weather are outside the first version. Contact Us is the selected page for the separate React exercise.

# NextStop Travel browser tests

These results cover the ten static pages and the separate React Contact Us build, served locally on Windows. The working copy included the phone validation, destination titles, Ksamil description and catalog logo fixes.

## Results

| Check | Google Chrome | Microsoft Edge | Observed behavior |
| --- | --- | --- | --- |
| Layout at 320, 375, 768 and 1440 px | Pass | Pass | No page-level horizontal overflow. Navigation links stayed within the viewport. |
| Page structure | Pass | Pass | Each page had a title, meta description, main landmark and H1. Images had alt attributes and form fields had labels. |
| First Tab press | Pass | Pass | Focus moved to a link with a browser or custom outline on every page. |
| Home | Pass | Pass | Show More Reviews increased the count from three to six. Show Less restored three. The FAQ opened. |
| About Us | Pass | Pass | Read our story revealed the additional text. |
| Destinations | Pass | Pass | City showed two cards. The comparison table kept all six rows. The logo opened Home. |
| Destination details | Pass | Pass | The first zoom control opened the photo dialog on each of the six pages. |
| Saved destinations | Pass | Pass | The empty state appeared with no favorites. Saving all six places made all six appear under Saved destinations. |
| Quote forms | Pass | Pass | An empty submission focused the name field. A valid submission cleared the name field. Both implementations rejected `123456e2` as a phone number. |

The main site's optional phone field also accepted an empty value, seven digits, fifteen digits and `+38344123456`. It rejected six digits, sixteen digits and embedded spaces.

## Keyboard and pointer results

In headless Chrome and Edge at 1440 × 900, Tab and Shift+Tab each reached every initially visible, enabled tab stop counted below. Counts represent distinct elements per page, including repeated navigation links. The test used the existing React build.

| Page | Elements reached in each direction, per browser |
| --- | ---: |
| Home | 30 |
| About Us | 17 |
| Destinations | 33 |
| Contact Us | 24 |
| Ksamil, Prizren, Theth and Ulcinj | 24 each |
| Rugova and Tetovo | 25 each |
| React Contact Us | 24 |
| **Total** | **274** |

Enter toggled the story, reviews, FAQ answers and favorites. For all 18 photo buttons, Enter opened the dialog with focus on Close. Escape closed it and returned focus to the same button. Neither browser reported uncaught JavaScript exceptions during the walkthrough. A separate file check resolved 245 local HTML references, including fragment targets.

### Visual follow-up in Chrome and Edge

We repeated the pointer checks with transitions enabled and inspected screenshots and computed styles.

- On both Contact Us forms the date field had a visible outline and highlighted the selected month, day or year. Chrome moved between segments with Tab. Edge used the arrow keys within the field.
- All six catalog cards moved up 6 px on hover. The comparison table stayed in place and all six links were underlined on hover.
- The 18 photo controls used the zoom-in cursor. The place links on Rugova and Tetovo showed an underline on hover.

## Test scope

The tests used headless browsers and emulated viewport widths. The favorites and form submission results include earlier runs in the same review. The latest run rechecked phone rejection in both forms.

The keyboard walkthrough checked reachability and the interactions listed above. It did not activate every link or test physical devices and screen readers.

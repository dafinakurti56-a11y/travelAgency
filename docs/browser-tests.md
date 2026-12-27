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

## Scope and remaining checks

The tests used headless browsers and emulated viewport widths. The favorites and form submission results include earlier runs in the same review. The latest run rechecked phone rejection in both forms.

Before the presentation, use Tab and Shift+Tab to walk through all controls. Check focus and hover visibility, open a photo with Enter, close it with Escape and confirm focus returns to the original control. Physical devices and screen readers were outside this test run.

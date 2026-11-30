# Bootstrap class practice: developer portfolio: my answers

## 1. Which Bootstrap classes controlled the layout of the hero?
row g-0 align-items-stretch with two col-lg-6 columns. The image uses w-100 h-100 object-fit-cover, and the text column uses d-flex align-items-center.

## 2. Which classes changed the layout of the service items at different widths?
row g-4 with col-md-4. Items stack on small screens and sit three across from medium screens up

## 3. Which values did you check in each progress bar?
aria-valuenow and style="width" match the visible percentage: 90, 85, and 80.

## 4. Which classes controlled the grid of projects?
row g-4 with col-6 col-lg-3: two per row on small screens, four on large screens.

## 5. Which styles did you keep in `custom.css`, and why?
Colors, section backgrounds, the round .service-mark circles, the .eyebrow text, rounded images, and feedback card borders. Bootstrap doesn't provide these brand styles

## 6. Which section pattern can you use again in your own portfolio?
section > container > heading > row g-4 > col-* items. It works for any section by changing the column classes.

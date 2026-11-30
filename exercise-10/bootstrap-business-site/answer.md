# Bootstrap class practice: business site: my answers

## 1. Which Bootstrap classes did you use for the navbar?
I used navbar, navbar-expand-lg, navbar-brand, navbar-toggler, collapse, navbar-collapse, navbar-nav, nav-item and nav-link. I also used container, ms-auto, and btn btn-primary for the "Start a project" button.

## 2. Which value on the navbar button points to the menu?
The button has data-bs-target="#siteMenu". The menu has id=-siteMenu-, so the button opens that menu.

## 3. Which grid classes changed the layout of the hero?
I used container, row, align-items-center, g-4 and col-lg-6. On small screens the text and the image are one below the other. On large screens they are in two columns. The image has img-fluid so it fits inside its column.

## 4. Which classes controlled the layout of the service cards?
I used row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4 on the row. This gives 1 column on small screens, 2 on medium screens and 3 on large screens. Each service has a col wrapper and a card h-100 with a card-body.

## 5. Which styles did you keep in `custom.css`, and why?
I kept the brand colors, the section backgrounds, the logo size and the style of the client boxes. Bootstrap does not have these, so I made them myself. I used Bootstrap for layout, spacing, cards, buttons and forms.

## 6. Which section of the page was the easiest to plan with Bootstrap classes?
The services section was the easiest, because the three items have the same shape. I made one card first, and then I copied it.

## 7. Which section needed the most tests and checks?
The navbar needed the most tests. I checked that the button target matches the menu id, and that the menu opens and closes on a narrow window.

## 8. Which class made the navbar change between the desktop behavior and the mobile behavior?
navbar-expand-lg. On large screens the links show in a row. On small screens they go into the menu button.

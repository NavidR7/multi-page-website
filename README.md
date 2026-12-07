# Pacific Bridge Trading

A small multi-page website for a fictional independent parts trading and manufacturer's rep company.

## AI DEVELOPMENT LOG

Copilot Prompt 1:

Make the home page look more modern and less plain. Improve the hero section and the spacing in styles.css but keep the same pages and color scheme.

Copilot Prompt 2:

Add a hover effect to the .card boxes in styles.css so they lift up a little and get a shadow when I hover over them.

Copilot Prompt 3:

Check that the nav links between index.html, about.html, products.html and contact.html all work and that the layout still works on a phone screen. Fix anything that is broken.

One problem I encountered:

Copilot checked the links and said they all worked, but it said it could not actually look at the phone layout because it did not have a browser. It only checked by reading the CSS.

How I fixed it:

I ran python -m http.server 8000 in the Codespaces terminal, opened the site on port 8000 and clicked through every page. Then I made the browser window smaller to check the phone layout myself and the nav and cards stacked like they should.

One change I made myself without Copilot:

I changed the accent color in styles.css from orange #c56a2d to green #2a7d4f. That changed the buttons and the active nav link to green.

## Short answers

1. How does your website move from one page to another?

The site moves between pages with the a tag inside a nav. Each link uses href to go to a different .html file like about.html or products.html.

2. How does one CSS file control the appearance of all three pages?

Each page has a link tag in the head that says rel="stylesheet" href="styles.css". That way one CSS file styles every page the same.

3. Where did you use Flexbox or Grid?

Flexbox is on the header-inner so the logo and nav sit in a row. The nav ul also uses Flexbox for the links. CSS Grid is on the card-grid sections so the cards line up in columns.

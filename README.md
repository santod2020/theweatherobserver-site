# The Weather Observer website

The product website for The Weather Observer, a 10-inch weather display for your shelf.

- `index.html` holds all three pages: Home, Right now (`#right-now`) and Before you buy (`#before-you-buy`).
- `img/` holds the device screenshots, the logo, and saved copies of the barograph trace and extremes map that the Right now page falls back to if the server doesn't answer.
- The Right now page loads the latest images from weatherobserver.duckdns.org and checks again every five minutes.
- Order buttons go to the Pricing page on the Google Site, where the PayPal button is.

- `site.css`: styles shared by all pages.
- `privacy/index.html`: the Privacy Policy, copied word for word from the Google Site (Meta and others link to it).

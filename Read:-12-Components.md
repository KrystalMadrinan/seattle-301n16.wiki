## Components

### Partials

* If you need to reuse a bundle of code over and over again, you can do it with partials.
* You basically create a new file with said bundle of code, then use EJS to link that in whatever file you want.
* This is mostly used and helpful for nav bars and footers.
* Using partials would look something like this: `<%- include('partials/footer') %>`
# SN STORE demo storefront

A responsive, static ecommerce demo for an independent anime-inspired gift and collectibles shop. Built with HTML, CSS and vanilla JavaScript so it can be hosted on standard Hostinger web hosting without a build step, database or secrets.

## Local preview

1. Open this `outputs` folder in a terminal.
2. Start a local static server. For example, with Python installed:

   ```bash
   python -m http.server 8000
   ```

3. Open [http://localhost:8000](http://localhost:8000).

You can also open `index.html` directly, but a local server gives a more realistic preview. There is no build command or `.env` file because this project uses no build tools or environment variables.

## Pages and features

- Home, category links, featured products and call to action
- Shop with 15 fictional products, category filters, search and sorting
- Product detail views, quantity selection and original inline SVG illustrations
- Cart with local storage persistence, editable quantities and removal
- Validated checkout form, demo payment choice, generated confirmation number and order summary
- Sample demo reviews and a review form that only displays a note for the current page session
- About, Contact, Shipping, Returns, Terms and Conditions, and Privacy Policy
- Responsive navigation, footer, SEO descriptions, keyboard focus states, reduced-motion support and empty, brief checkout loading, validation and confirmation states

All prices use INR consistently. Product concepts, artwork and sample customer reviews are fictional; the store does not claim official affiliation with an anime or entertainment property.

## Demo behavior and limitations

- The cart is saved in the browser's local storage. Clear the site's browser data to reset it.
- Checkout asks for fictional demo contact and delivery details solely to demonstrate form validation. It has no card, CVV, bank or wallet fields and sends no form data to a server. Do not enter real personal information.
- On checkout, only the demo order number, product names, quantities and total are held in session storage so the confirmation can render. They are not sent to a server. The session data ends when that browser session ends.
- Contact, newsletter and review forms do not send or retain submissions. A submitted review is shown only in the current rendered page.
- There is no real inventory, order management, fulfillment, tax/shipping calculation, analytics, customer account or payment processing. A production launch needs a secure backend, a payment provider, privacy/consumer policy review and verified contact/shipping details. Payment integration is a future setup step.
- Google Fonts is an optional external typography request. If unavailable, the site falls back to system sans-serif fonts.

## Hostinger deployment (static hosting)

1. In Hostinger hPanel, open **Websites**, choose the target site and select **Manage**.
2. Open **Files → File Manager** and enter the site's `public_html` directory (use the domain's document root if it differs).
3. Upload the contents of this `outputs` folder: `index.html`, `styles.css`, `app.js` and `README.md`. Keep `index.html` directly inside the document root. No npm install or build is required.
4. Visit the site's HTTPS address and check the home, shop, product, cart and checkout screens on desktop and mobile widths. Use fictional details only; confirm the checkout produces a demo confirmation and no payment screen.
5. If the domain is not yet attached, use Hostinger's domain setup for that site and enable its SSL certificate/HTTPS before sharing the site.

For a Git-based workflow, commit this folder to a repository, then use Hostinger's Git deployment tool (if included in the hosting plan) to deploy the repository's `outputs` directory as the site's document root. Since this is static, configure no build command; if Hostinger requires a publish directory, set it to `outputs`. Re-upload/redeploy after updates.

This guide does not publish the website or connect a real payment provider.

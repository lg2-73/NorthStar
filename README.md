# Northstar

Northstar is a technology discovery website prototype designed to help young people explore electronics and games, understand product differences, and explain their interests clearly to parents.

## What's included

- Product discovery for phones, laptops, gaming PCs, and consoles
- Game discovery with platform, genre, ESRB rating, and keyword filters
- Four demonstration agent workflows:
  - Product Finder
  - Product Comparison
  - Product Recommendation
  - Parent Presentation
- Responsive, forest-green and cream visual design

## Run locally

Open `index.html` in a web browser.

## Publish with GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html` and this `README.md` to the repository's root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. Wait for GitHub Pages to publish the site. The Pages screen will show the website URL.

## Important prototype notes

This is an early front-end prototype. Product and game listings are sample data, not live inventory. Prices are illustrative and should be checked with retailers.

The agent panels demonstrate basic workflows using local JavaScript and sample catalog data. They are not connected to a live AI model, web-search service, or live product database yet.

No wishlist or purchasing functionality is included. Northstar does not process payments.

## Next development steps

- Connect a secure backend and product-data provider for current product details and prices.
- Connect an AI service through a backend (do not put private API keys in public browser JavaScript).
- Expand and verify the game catalog, platform compatibility, and ESRB information.
- Add tests for search, filters, comparisons, and printing.

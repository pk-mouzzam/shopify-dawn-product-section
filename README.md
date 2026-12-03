# Shopify Dawn · Mobile Add to Cart

[Open the mobile interaction demo](https://pk-mouzzam.github.io/shopify-dawn-product-section/).

A Liquid section that makes the main Dawn purchase button available after a shopper scrolls past it on mobile. The bar delegates the click to Dawn's original product form, preserving the selected variant, quantity, and theme cart behavior.

## Install in a Dawn theme

1. In Shopify, open **Online Store → Themes**. For a storefront preview, duplicate the Dawn theme and edit the duplicate.
2. Under **Sections**, create `mobile-add-to-cart.liquid` and paste the [section code](sections/mobile-add-to-cart.liquid).
3. Open a product template in the theme editor and add **Mobile add to cart**. Set the button label if needed.
4. Test at 749 px or narrower. Select a variant and quantity, scroll below the main purchase button, and use the sticky action.

## Behavior

- The bar stays hidden on desktop and while the original purchase button is in or below the viewport.
- If Dawn disables the original button, such as for an unavailable variant, the sticky action is disabled as well.
- The section looks for the main Dawn `product-info` and its native Add to Cart submit button. Customized themes that changed those selectors may need corresponding edits.

The browser demo uses a sample product form to illustrate scrolling, variant availability, and quantity handling. The Liquid section runs in Shopify after installation.

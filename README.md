# OpenCart Storefront Quality Assessment
11 December 2026 · Executed by Bhoomika K on https://demo.opencart.com

## Scope

**Covered:** Product page, add to cart, cart update, checkout page, guest validation, search and signed-out order history.

**Not covered:** Order submission, logged-in features and mobile view.

## Test results

| Action | Expected Result | Actual Result | Status | Screenshot |
|---|---|---|---|---|
| Open the featured iPhone | Show the iPhone price and stock status. | The product page lists $123.20 and In Stock. | Pass | [Product](evidence/product-iphone.jpg) |
| Add one iPhone | Show one item at $123.20 in the cart indicator. | The cart indicator changes to one item at $123.20. | Pass | [Added](evidence/added-one.jpg) |
| Open Shopping Cart | Show $123.20 for the unit price, line total and cart total. | Unit price, line total and cart total are each $123.20. | Pass | [One unit](evidence/cart-one.jpg) |
| Change quantity to 2 and click Update | Show $246.40 for both the line total and the cart total. | The line total is $244.40. The cart total is $246.40. See BUG-001. | Fail | [Two units](evidence/cart-two.jpg) |
| Open Checkout with both units | Show a line total of $246.40 for two iPhones and display the shipping and payment sections. | The two-unit iPhone line shows $244.40. The shipping and payment sections are visible. See BUG-001. | Fail | [Checkout](evidence/checkout-summary.jpg) |
| Choose Guest Checkout and continue with empty fields | Ask for valid contact and address details. | The page requests valid contact and address details. | Pass | [Validation](evidence/guest-validation.jpg) |
| Search for iPhone | Show the matching iPhone. | The matching iPhone appears. | Pass | [Match](evidence/search-iphone.jpg) |
| Search for ZZQA404XY | Report that no product matches. | The page reports that no product matches. | Pass | [No match](evidence/search-no-match.jpg) |
| Open Order History while signed out | Show the Returning Customer login form. | The Returning Customer login form opens. | Pass | [Login required](evidence/order-history-signed-out.jpg) |

## BUG-001: Cart line total is wrong when quantity is 2

**Severity:** Medium

**Steps**

1. Add one iPhone to the cart.
2. Open Shopping Cart.
3. Change the quantity to 2.
4. Click Update.

**Expected:** The line total is $246.40 (2 x $123.20).

**Actual:** The line total is $244.40, while the cart total is $246.40.

**Evidence:** [Two units](evidence/cart-two.jpg), [Checkout](evidence/checkout-summary.jpg)

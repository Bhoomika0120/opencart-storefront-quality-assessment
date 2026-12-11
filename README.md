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

## Cart retest

**Executed by AI assistant** · 11 December 2026 · Chrome · OS unverified

Each test used a cart with a single product. The iPhone unit price was $123.20. The comparison product was a $2,000.00 MacBook Pro. Its cart showed no eco-tax charge. It carried a stock warning, but the cart allowed quantity updates. The invalid-input checks used the expectations below as usability criteria.

| Action | Expected | Actual | Status | Screenshot |
|---|---|---|---|---|
| iPhone × 2 | Line and cart total $246.40. | Line $244.40. Cart $246.40. | Fail | [View](evidence/cart-retest/iphone-2.jpg) |
| iPhone × 3 | Line and cart total $369.60. | Line $365.60. Cart $369.60. | Fail | [View](evidence/cart-retest/iphone-3.jpg) |
| iPhone × 5 | Line and cart total $616.00. | Line $608.00. Cart $616.00. | Fail | [View](evidence/cart-retest/iphone-5.jpg) |
| MacBook Pro × 2 | Line and cart total $4,000.00. | Line and cart both $4,000.00. | Pass | [View](evidence/cart-retest/mac-2.jpg) |
| MacBook Pro × 3 | Line and cart total $6,000.00. | Line and cart both $6,000.00. | Pass | [View](evidence/cart-retest/mac-3.jpg) |
| MacBook Pro × 5 | Line and cart total $10,000.00. | Line and cart both $10,000.00. | Pass | [View](evidence/cart-retest/mac-5.jpg) |
| Update quantity to 0 | Remove the item or ask for a positive quantity. | The item disappeared. The cart total became $0.00. | Pass | [View](evidence/cart-retest/zero.jpg) |
| Update quantity to -1 | Reject the negative quantity and keep the original item. | The item disappeared. The cart total became $0.00. | Fail | [View](evidence/cart-retest/negative.jpg) |
| Update quantity to abc | Reject the text and keep the original item. | The item disappeared. The cart total became $0.00. The page reported a successful update. | Fail | [View](evidence/cart-retest/text.jpg) |
| Update quantity to 1.5 | Ask for a whole number. | The field returned to 1. The page reported success, and the total stayed $123.20. | Fail | [View](evidence/cart-retest/decimal.jpg) |
| Update quantity to 999999 | If accepted, both totals should equal 999999 × $123.20, or $123,199,876.80. | The cart kept 999999 and marked the item with three asterisks. Line $121,199,880.80. Cart $123,199,876.80. | Fail | [View](evidence/cart-retest/large.jpg) |
| Remove the only item | The cart is empty and its total is zero. | The page said the cart was empty. The cart indicator showed 0 items and $0.00. | Pass | [View](evidence/cart-retest/remove.jpg) |
| Change USD to EUR with one iPhone | Show euro prices. The unit price, line total and cart total should match for one item. | All three changed from $123.20 to 114.06€. Quantity stayed at 1. | Pass | [View](evidence/cart-retest/euro.jpg) |

BUG-001 reproduced at all three iPhone quantities. The line was short by $2.00 at quantity 2, $4.00 at quantity 3 and $8.00 at quantity 5. **Possible cause:** The line calculation may count the $2.00 eco tax once per line. The cart breakdown showed $4.00, $6.00 and $10.00 in eco tax respectively. The calculation itself was not inspected.

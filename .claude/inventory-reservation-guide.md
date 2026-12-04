# Inventory Reservations

## How `inventory_reservations` gets populated

A row is created at the start of checkout (`POST /orders`), **not** when an item is added to the cart. Reservations guarantee the stock stays available while the payment is being processed. There is one row per order line (`orderId`, `variantId`, `quantity`), and every row's `expiresAt` is 15 minutes after checkout started (`RESERVATION_TTL_MINUTES` in `orders.types.ts`).

`productVariants.stockQuantity` is **not** decremented when the reservation is created — only when the payment succeeds (see below).

## Stock check at checkout

The order doesn't exist yet when stock is checked, so the check works from the caller's **active cart lines** (`cart_items` joined to `product_variants`), not from `order_items`:

- for each cart line, look up the variant's `stockQuantity` (`cartItems.variantId` === `productVariants.id`).
- sum the **live** reservations for those variants: `status = 'active'` **and** `expiresAt > now`. Lapsed holds are ignored even though their status is still `active` (see "Lapsed holds" below). This is `reservedQuantities()` in `orders.utils.ts`.
- calculate availability per line:
  `productVariants.stockQuantity - SUM(live reservations for that variant) >= cart line quantity`?
- is the stock available for every line?
  - if NO, stop. No order, no order items, no reservations, no payment. Return `409 INSUFFICIENT_STOCK` (or `409 ITEM_UNAVAILABLE` if the product is no longer `active`).
  - if YES, create the order (`pending`), its order items, the reservations (`active`), and a `pending` payment, and mark the cart `converted`.

**IMPORTANT:**

- The stock check and every insert run in **one synchronous better-sqlite3 transaction**, so two concurrent checkouts can't both claim the same stock or convert the same cart.
- Write `expiresAt` with `toISOString()`. It's compared as a string against `new Date().toISOString()`, so a different format (e.g. SQLite's `YYYY-MM-DD HH:MM:SS`) breaks the comparison.

## Reservation lifecycle

Statuses are `active` → `fulfilled` or `expired`. Rows are never deleted; every update is conditional on `status = 'active'`.

| Event                                                      | Reservation | Stock (`stockQuantity`)                | Where                                                   |
| ---------------------------------------------------------- | ----------- | -------------------------------------- | ------------------------------------------------------- |
| Checkout starts                                            | `active`    | unchanged                              | `checkout()` in `orders.service.ts`                     |
| Payment succeeds                                           | `fulfilled` | decremented by each hold's `quantity`  | `checkout()` in `orders.service.ts`                     |
| Payment declined / gateway error                           | `expired`   | unchanged                              | `failCheckout()` → `expireHolds()` in `orders.utils.ts` |
| Pending order cancelled (`POST /orders/:id/cancel`, admin) | `expired`   | unchanged                              | `cancelPendingOrder()` → `expireHolds()`                |
| Refund (`POST /payments/:id/refund`)                       | unchanged   | restocked only if the order was `paid` | `refundPayment()` in `payments.service.ts`              |

- On a successful payment, holds that lapsed **during** the gateway call are still fulfilled — the money has already been taken. Stock is decremented from the fulfilled holds (`UPDATE ... RETURNING`), not from the order items.
- A refund of a `fulfilled` order doesn't restock: the goods have shipped, so they aren't back in the warehouse.

## Lapsed holds

There is no background job. When a hold passes `expiresAt` it keeps `status = 'active'`, but the stock check above stops counting it, so the stock is effectively released. The order itself stays `pending` until it is paid or cancelled; nothing auto-cancels it.

## Not covered by reservations

- **Cart writes** (`POST /cart/items`, `PATCH /cart/items/:id`) check the quantity against the raw `stockQuantity`, not net of reservations. A cart can therefore hold items that are currently reserved by someone else's checkout; the reservation-aware check only happens at checkout.
- **Product detail** (`GET /products/:slug`) reports `inStock` as `stockQuantity > 0`, also ignoring reservations.

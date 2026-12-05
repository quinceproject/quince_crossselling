# Quince Cross-selling: Admin API

Quince Cross-selling has **no endpoint of its own**. It adds two lists of related
products to the product, **spare parts** and **set items**, through the PrestaShop 9.2
extra properties mechanism. Both lists are therefore read and written through the
native Admin API `Product` resource, under `extraProperties`, with the native product
scopes (`product_read`, `product_write`).

The recommendations themselves (bought together, accessories, category, best sellers)
are computed by the shop and are not available through the API.

---

## 1. The two lists

| Property | Label in the product form | What it is |
|---|---|---|
| `spare_parts` | Spare parts list | spare parts of this product, in the order they show on the product page |
| `set_items` | Set items list | items of this set, in the order they show on the product page |

Both stand in the product form right under the native **Related products**. Both are
**per shop**: in a multistore each shop has its own lists.

A set item list does **not** turn the product into a PrestaShop pack. The set stays an
ordinary product with its own stock and price; the list only tells the customer what is
inside. Nothing in these lists changes stock, price or availability.

---

## 2. Format

The value is text: **product references (SKU) separated by commas**, in the order they
should show. The product form shows a product search, but the database and the API
keep the list of references.

```
ABC-100,ABC-101,ABC-102
```

- A set item may carry a quantity after a colon: `ABC-101:2`. The shop accepts it and
  ignores it when matching products; the carousel does not show it.
- A reference the shop does not know stays in the list. It shows up by itself once a
  product with that reference reaches the shop, so the order of imports does not
  matter.
- Repeated references count once. A reference is at most 64 characters; the whole
  field is at most 4000 characters (about 250 references).

---

## 3. Reading and writing

```http
GET /admin-api/products/{productId}?shopId=1
```

```json
{
  "productId": 21,
  "extraProperties": {
    "quince_crossselling": {
      "spare_parts": "ABC-100,ABC-101",
      "set_items": ""
    }
  }
}
```

Writing goes through the native `PATCH /admin-api/products/{productId}` with the same
`extraProperties` structure and the `product_write` scope. See the PrestaShop Admin API
documentation for authentication and the rest of the product resource.

---

## 4. What the shop shows

On the product page, when the elements are switched on in Quince Engine (Product page
screen):

- **Spare parts** of the product, from its own `spare_parts` list.
- **Fits**: on a part's page, the products whose `spare_parts` list contains it.
- **Set items** of the product, from its own `set_items` list.
- **In sets**: on an item's page, the sets whose `set_items` list contains it.

The reverse lists ("Fits", "In sets") are computed by the shop from the lists
of other products; they are not stored and not available through the API.

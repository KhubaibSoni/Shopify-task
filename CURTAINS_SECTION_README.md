# Curtains Product Section — Setup Guide

The `curtains-product` section (`sections/curtains-product.liquid`) is a custom product page template for configurable curtains. It replaces the default variant UI with a width dropdown that automatically maps to the correct Fabric Panels variant.

---

## Required Product Structure

### Options (must be named exactly)

| Option Name     | Example Values                                          | Shown in UI |
|-----------------|---------------------------------------------------------|-------------|
| `Drop`          | `Short (120 cm)`, `Medium (160 cm)`, `Long (200 cm)`, `Extra Long (240 cm)` | Yes — as buttons |
| `Fabric Panels` | `1 Panel`, `2 Panels`, `3 Panels`, `4 Panels`          | No — auto-selected via width mapping |

Variants are all combinations of Drop × Fabric Panels (e.g. 4 drops × 4 panel counts = 16 variants).

### Variant Naming Format

- Panel option values must follow the pattern `1 Panel`, `2 Panels`, `3 Panels`, etc.
  The section matches by finding the option value that **starts with** the mapped panel count number.

---

## Required Metafield

| Namespace | Key        | Type        | Purpose |
|-----------|------------|-------------|---------|
| `custom`  | `mappings` | JSON (object) | Maps curtain width (cm) to number of panels required |

### Metafield Value Format

A flat JSON object where keys are widths (as strings, in cm) and values are panel counts (integers):

```json
{
  "40": 1,
  "60": 1,
  "80": 2,
  "100": 2,
  "120": 3,
  "140": 3,
  "160": 4,
  "180": 4,
  "200": 4
}
```

This drives both the **Width dropdown options** and the **automatic Fabric Panels selection**.

---

## How It Works

1. Customer selects a **Drop** (height) using the visible buttons.
2. Customer selects a **Width** from the dropdown (populated from metafield keys).
3. The JS looks up the selected width in the mappings metafield to get the required panel count.
4. It finds the matching variant: `Drop = selected drop` + `Fabric Panels = N Panel(s)`.
5. The hidden variant ID input is updated and the form submits the correct variant.

---

## Pricing Logic

Prices are set **per variant** in Shopify — each Drop × Fabric Panels combination has its own price.

There is no client-side multiplication. The variant's stored price is displayed directly.

**Example:**

| Variant                        | Price (set in Shopify) |
|-------------------------------|------------------------|
| Short (120 cm) / 1 Panel      | £500.00                |
| Short (120 cm) / 2 Panels     | £1,000.00              |
| Medium (160 cm) / 3 Panels    | £3,000.00              |

So to price correctly: set each variant's price to `price per panel × panel count` in the Shopify admin.

---

## Template Assignment

Assign the product to use the `curtains` template in the Shopify admin:

1. Go to the product in admin.
2. Under **Theme template**, select `curtains`.
3. Ensure the `curtains-product` section is added to that template.


# Design Preview Studio

A design-preview studio, built for the same retail and wholesale apparel business as the
[order management system](https://github.com/i8raheem/apparel-order-management-system). It places embroidery files (DST and PES at
true millimetre size) on product images before production.

> Showcase repository: a screenshot and a description only. The screen was captured on a sample order; the
> client's logo and product pieces are blurred.

## What it does

- Opens the design jobs of the order system and the files each order needs.
- Reads embroidery files (DST and PES) at their true size in millimetres.
- Places them on the product image, so the design can be checked before anything is stitched.

## My role

Requirements, specification, acceptance testing; built AI-assisted. Windows desktop application.

```mermaid
flowchart LR
  A[Order in the OMS] --> B[Design job in the studio]
  B --> C[Embroidery file<br/>DST or PES]
  C --> D[True size in mm]
  D --> E[Placed on the product image]
  E --> F[Checked before production]
```

## Screenshots

**Design workspace (sample order)**

![Design workspace (sample order)](docs/screenshots/01-workspace.jpg)


## How it was built

Built AI-assisted with Claude Code: I gathered the requirements, wrote the specification, and reviewed and tested every release.

---

Source code is private and available on request.
[LinkedIn](https://www.linkedin.com/in/ibgoush/)

All rights reserved. No licence is granted to use, copy or modify any part of this repository.

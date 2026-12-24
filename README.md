# Estima

Collision repair estimating in the browser, from the damaged part to a printed claim.

**[Open the live demo](https://adelehshafi.github.io/estima-demo/)** · [Persian version](https://adelehshafi.github.io/estima-demo/?lang=fa)

> **Status:** Client-side interactive demo. No live backend or payments connected. Customers, insurers, parts prices, and labor times are samples.

## The business problem

Repair estimates are slow to write and easy to dispute. Labor gets counted twice, a required calibration is forgotten, or a total loss is noticed after work has started. The workshop, the insurer, and the customer then argue over the same document.

## Try it in 60 seconds

1. Click a damaged part on the vehicle and choose to repair or replace it.
2. Open **Work check** to see related operations the estimate has missed, and add one.
3. Open **Costs** and look at the total-loss gauge.
4. Open **Documents**, preview the official estimate, and choose **Print or PDF**.
5. Export the claim as CSV or JSON.
6. Switch to Persian with the **فا** button.

## Architecture and edge cases

| Problem or failure | How the demo handles it | Production pattern |
| --- | --- | --- |
| Shared labor is charged twice | A labor overlap line deducts it from the total | Versioned labor rules from a licensed data source |
| Required work is left out | A rule check lists missing operations and their cost | Rules maintained for each make and model |
| Repair costs more than it should | A threshold, set as a share of vehicle value, warns of a total loss | Current market values and insurer-specific limits |
| An edit was a mistake | Undo and redo restore the estimate | Saved revisions with author and time |
| The printed copy differs from the screen | The document preview is what gets printed | Server-made PDF, stored with the approved claim |

## Flow

```text
Vehicle model --> Selected part + action --> Cost engine --> Totals
                                                 ^              |
                                                 |              v
                                            Work check    Total-loss check
                                         (missing work)         |
                                                                v
                                                   Print / PDF / CSV / JSON
```

## Security, accessibility, and scope

| In this browser demo | Added by a production backend |
| --- | --- |
| Claims are stored in this browser only | Shared database with backups |
| Prices and labor times are samples | Licensed parts, labor, and vehicle data |
| Anyone using the page can edit or approve | Sign-in, roles, and an approval history |
| Files are created in the browser | Protected storage for photos and documents |

Part search and keyboard shortcuts are included. The demo has not had a formal accessibility or security audit. It is inspired by professional tools such as Audatex and Cogniseven and has no affiliation with them.

## Local preview

1. Download the repository and open `index.html` in a browser. No build step is required.
2. To host it, publish the repository with GitHub Pages.

## Related demos and contact

[AdMetrics AI Pro](https://adelehshafi.github.io/admetrics-ai-pro/) is another rules-based console. [OmniSync Pro](https://adelehshafi.github.io/ecommerce-erp-sync-demo/) covers invoices and system sync.

To discuss a similar project, see [github.com/Adelehshafi](https://github.com/Adelehshafi).

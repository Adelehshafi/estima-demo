# Estima

Collision repair estimating in the browser, from the damaged part to a printed claim.

**[Open the live demo](https://adelehshafi.github.io/estima-demo/)** · [Persian version](https://adelehshafi.github.io/estima-demo/?lang=fa)

> **Status:** Client-side interactive demo. No live backend or payments connected. Customers, insurers, parts prices, and labor times are samples.

![A pickup truck in the 3D damage map, with the estimate beside it](docs/estimate.jpg)

## The business problem

Repair estimates are slow to write and easy to dispute. Labor gets counted twice, a required calibration is forgotten, or a total loss is noticed after work has started. The workshop, the insurer, and the customer then argue over the same document.

## Try it in 60 seconds

1. Click a damaged part on the vehicle and choose to repair or replace it.
2. Open **Work check** to see related operations the estimate has missed, and add one.
3. Open **Costs** and look at the total-loss gauge.
4. Open **Documents**, preview the estimate of record, and choose **Print or PDF**.
5. Export the claim as CSV or JSON.
6. Open **System & Security Inspector** at the bottom of the page and run a failure, such as two adjusters editing one line (`409`) or a rate-limited parts lookup (`429`).
7. Switch between English and Persian with **EN | FA**. English uses US dollars, miles, and US-market vehicles. Persian uses tomans, kilometers, and the Iranian market. Your lines and edits stay.

## Architecture and edge cases

| Problem or failure | How the demo handles it | Production pattern |
| --- | --- | --- |
| Shared labor is charged twice | A labor overlap line deducts it from the total | Versioned labor rules from a licensed data source |
| Required work is left out | A rule check lists missing operations and their cost | Rules maintained for each make and model |
| Repair costs more than it should | A threshold, set as a share of vehicle value, warns of a total loss | Current market values and insurer-specific limits |
| Two adjusters edit the same line | The second save gets `409`, and the adjuster chooses which value stays | Version check with `If-Match` on every write |
| A supplier price loses a zero | The new price is held for a manager | Approval limits on the server |
| The connection drops | Changes wait in a queue, and each is sent once | Durable outbox with idempotency keys |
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

Press Ctrl+K (⌘K on a Mac) for every command and F to find a part. The Inspector also shows a live API trace, a before-and-after code diff, and a self-audit of the page. Its requests are simulated in the browser. The demo has not had a formal accessibility or security audit. It is inspired by professional tools such as Audatex and Cogniseven. Vehicle and tool names belong to their owners, and there is no affiliation with any of them.

## Local preview

1. Download the repository and open `index.html` in a browser. No build step is required.
2. To host it, publish the repository with GitHub Pages.

## Credits

Three.js (MIT), and the Vazirmatn, Plus Jakarta Sans, and JetBrains Mono typefaces (OFL 1.1).

## Related demos and contact

[AdMetrics AI Pro](https://adelehshafi.github.io/admetrics-ai-pro/) is another rules-based console. [OmniSync Pro](https://adelehshafi.github.io/ecommerce-erp-sync-demo/) covers invoices and system sync.

To discuss a similar project, see [github.com/Adelehshafi](https://github.com/Adelehshafi).

## License

The code is available under the [MIT License](LICENSE). Fonts and media keep their own licenses.

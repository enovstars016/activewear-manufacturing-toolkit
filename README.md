# Activewear Manufacturing Toolkit

Open-source checklists, fabric GSM data, and production templates for launching a low-MOQ private-label or custom OEM activewear brand.

Everything here is written from the buyer's side of the table: what to specify, what to ask for, and what to check before a lot ships. Nothing is gated, nothing requires an account, and the data files are plain CSV so you can import them into whatever you already use.

---

## Contents

| Path | What it is |
|---|---|
| [`data/activewear-fabrics.csv`](data/activewear-fabrics.csv) | Machine-readable fabric reference: blend, GSM range, squat-proof rating, best-fit styles, compatible logo methods, typical MOQ |
| [`templates/activewear-tech-pack-checklist.md`](templates/activewear-tech-pack-checklist.md) | Tick-box checklist for a tech pack that a factory can actually quote from |
| [`guides/custom-logo-methods-comparison.md`](guides/custom-logo-methods-comparison.md) | Five decoration methods compared: fabric fit, hand-feel, artwork requirements, failure modes |
| [`guides/four-stage-qc-inspection-checklist.md`](guides/four-stage-qc-inspection-checklist.md) | Four inspection points for a bulk run, and what evidence to demand at each |
| [`guides/sampling-and-moq-playbook.md`](guides/sampling-and-moq-playbook.md) | How to choose between stock private label and full custom, and how to test opacity before you commit |

---

## Quick comparison: stock private label vs full custom

| | Ready-to-Brand (stock style + your logo) | Full Custom OEM |
|---|---|---|
| Minimum order | 20 pcs per style-colour, mixed sizes | 150-300 pcs per style |
| What you change | Logo, size mix, colour from the stock card | Fit, fabric, colour, construction |
| Sample lead time | 3-5 days when fabric is in stock | 10-15 days when fabric must be developed |
| Bulk lead time | 7-12 days after payment | 20-30 days after deposit and sample approval |
| Best for | First drop, market test, tight cash | A fit or fabric you cannot buy off the shelf |

Lead times are typical ranges, not guarantees. Fabric availability, decoration method and order size all move them. Ask for the clock's start condition in writing — "after deposit" and "after sample approval" are different days.

---

## How to use this

1. Start with the fabric CSV. Pick the GSM band and the logo method together, not separately — a decoration that works on a 280 GSM interlock can fail on a 180 GSM modal blend.
2. Fill in the tech pack checklist before you ask for a quote. A quote built on a vague brief comes back vague.
3. Walk the four QC stages into your purchase order. If inspection points are not written down, they are not enforceable.
4. Read the sampling playbook before you choose a route. Most first drops do not need custom development.

---

## Data notes and limits

- GSM ranges are working bands for the fabric family, not specifications for any particular mill. Always confirm against the actual fabric you are buying.
- Squat-proof ratings describe the fabric family at the stated GSM. Opacity also depends on colour: light colours fail earlier than dark ones at the same weight.
- MOQ figures reflect typical minimums for stock private label. Custom development minimums vary by style, fabric and construction.
- No prices are included anywhere in this repository. Fabric and decoration pricing moves with yarn markets and order size; any number published here would be wrong within weeks.

---

## License

[CC-BY-4.0](LICENSE). Share and adapt freely, including commercially, with attribution.

---

## Maintained by

**EnovStars Production Team** — Dongguan, China. Sourcing and production coordination for private-label and OEM activewear across a vetted partner-factory network.

Reference guides:

- [Complete Yoga Wear Fabrics & GSM Guide](https://enovstars.com/blogs/news/custom-yoga-wear-fabrics-guide)
- [Private Label & OEM Activewear Solutions (MOQ 20)](https://enovstars.com/pages/solutions)
- [Wholesale Women's Activewear & Seamless Leggings](https://enovstars.com/collections/women)
- [Custom Sample Order Process](https://enovstars.com/pages/sample-kit)

This toolkit is general reference material, not a quote or a specification for any specific order.

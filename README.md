# Which AI Generators Add a Watermark?

## An Open Dataset

What AI image, video, and music makers say about the marks on their output, by product, plan, and region.

**Dataset overview:**
- **18 rows** from 8 companies
- Each row is linked to its source page
- Last checked: 2–18 November 2026

**Links:**
- [Dataset page](https://clipwipe.com/ai-generator-watermarks)
- [All Clipwipe datasets](https://clipwipe.com/datasets)

> This records what makers say. It is not a test of their output.

## Short Answer

Google says Gemini, Flow, and Gemini Notebook output gets a visible watermark in some plans and regions, with a switch to turn it off in others.

In India, South Korea, and Vietnam, the switch requires Google AI Ultra (Gemini app) or Ultra 20x (Flow). Gemini Notebook output is marked in these regions.

SynthID, Google's invisible mark, is not affected by the switch.

| Maker | Product | Visible watermark | Invisible mark | Content Credentials |
|---|---|---|---|---|
| Google | Gemini Apps | India, South Korea, Vietnam: automatic unless on AI Ultra. Elsewhere: a setting (no plan named) | SynthID | C2PA |
| Google | Flow | India, South Korea, Vietnam: automatic unless on Ultra 20x. Elsewhere: a setting | SynthID | Not recorded |
| Google | Gemini Notebook | Standard and Plus: automatic. Pro and Ultra: a setting, except in India, South Korea, and Vietnam | SynthID | Not recorded |
| OpenAI | Sora | **Discontinued.** While it ran: applied to downloads | None named | C2PA metadata |
| Microsoft | Designer | Not stated | Not recorded | C2PA |
| Pika | Free and paid plans | None (page dated 28 October 2026) | Not recorded | Not recorded |
| Luma | Dream Machine, Ray | Not stated | Not recorded | May be embedded |
| Higgsfield | Higgsfield | Not stated | May be embedded | C2PA may be embedded |
| Adobe | Firefly | Not stated | Not recorded | Attached automatically |
| Runway | Standard plan | None | Not recorded | Not recorded |

### Important Notes

- **Not stated:** The page read does not say.
- **Not recorded:** The field is empty in the data.

Neither means there is no watermark.

**Runway:** Only the Standard plan card on the pricing page mentions watermarks. This dataset says nothing about the Free, Pro, or Max plans.

**Sora:** OpenAI's [deprecations page](https://developers.openai.com/api/docs/deprecations) lists the Videos API and Sora 2 models with a notice date of 24 March 2026 and a shutdown date of 24 September 2026. The Sora row describes the rule that applied while the product ran.

## Coverage

| Companies / Products | Last checked (2026) |
|---|---|
| Google (10 rows), Microsoft (1) | 2 November |
| Pika (2), Luma, Higgsfield, Adobe (1 each) | 4 November |
| Runway (1) | 7 November |
| OpenAI (1) | 18 November |

Makers not listed above are not covered.

## Files

| File | Contents |
|---|---|
| `ai-generator-watermarks.csv` | 18 rows, 15 columns |
| `ai-generator-watermarks.json` | The same 18 rows as a JSON array |

## Columns

| Column | Meaning |
|---|---|
| `key` | Stable row ID. The Runway ID reads `runway_standard_and_above`; the row itself covers the Standard plan |
| `generator` | Company |
| `product` | Product or app |
| `media` | Image, video, or music |
| `plan` | Plan the row applies to |
| `region` | Region the row applies to |
| `visible_watermark` | `applied_automatically`, `user_setting`, `applied_on_downloads`, `not_applied`, or `not_stated` |
| `visible_detail` | What the source says |
| `invisible_mark` | Invisible mark the source names, if any |
| `content_credentials` | Provenance metadata the source names, if any |
| `source_url` | The maker's page this row rests on |
| `source_updated` | Date shown on that page; empty if none |
| `caveat` | Limits of the reading |
| `source_check` | Result of the last automated check of the source |
| `checked` | Date the row was last confirmed against the source |

## Sources

Every row has its own `source_url`, a page published by the maker:

- Google help pages for Gemini, Flow, and Gemini Notebook
- OpenAI
- Microsoft Support
- Pika pricing
- Luma and Higgsfield terms
- Adobe's Firefly plans FAQ
- Runway pricing

Quoted text belongs to its owner.

## Updates

This repository is a snapshot. It is updated when rows change on the dataset page, with no fixed schedule.

Check each row's `checked` date, and open `source_url` before relying on a row. Makers change these rules.

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

You may reuse the data, including commercially.

The licence covers our compilation and wording.

## How to Cite

Credit Clipwipe with the dataset's name and a link to its page:

> Clipwipe, "AI generator watermarks", https://clipwipe.com/ai-generator-watermarks (CC BY 4.0), rows checked November 2026.

Corrections are welcome: open an issue with the row `key` and a link to the maker's page.

# CIN and LLPIN checker

Paste a list of Indian company (CIN) and LLP (LLPIN) numbers and see what each one means.

**Live page:** _add your link here_

## What it does
- Says whether each number is correctly formed, and if not, what is wrong
- Shows company or LLP, listed or unlisted, state, year and company type
- Suggests a fix for mix-ups such as the letter O typed for zero
- Flags repeated numbers, filters results and exports CSV
- Runs entirely in the browser; pasted data is not sent anywhere

## How a CIN is read
Example: `L17110MH1973PLC019786`

| Characters | Part | Meaning |
|---|---|---|
| 1 | `L` | Listed (`U` is unlisted) |
| 2–6 | `17110` | Industry code |
| 7–8 | `MH` | State or registrar code |
| 9–12 | `1973` | Year of incorporation |
| 13–15 | `PLC` | Company type |
| 16–21 | `019786` | Registration number |

An LLPIN is 3 letters and 4 digits (`AAA-1234`). It holds no state or year.

## Try these
| Input | Expected |
|---|---|
| `l17110 mh 1973 plc 019786` | Valid |
| `AAA1234` | Valid LLPIN |
| `U72200KA2O15PTC012345` | Not valid, fix suggested |
| `U12345XX2030ABC000001` | Not valid: state, year and type |
| `F06994` | Not valid: foreign company number |

## Run it
Open `index.html` in a browser. There is no build step. To publish, use GitHub Pages: Settings, Pages, deploy from `main`, root folder.

## Limits
- "Valid" means correct format, not that the company or LLP exists. Check the MCA portal.
- No official MCA format specification was found in the research; code lists come from secondary sources.

## Sources
- https://www.bajajfinserv.in/what-is-cin
- https://ofinlegal.com/tools-calculators/cin-llpin-lookup
- https://legaljini.com/tools/cin-search
- https://eazyreach.app/cin-number-search
- https://www.pib.gov.in/PressReleasePage.aspx?PRID=2210213&lang=1&reg=1

Built with help from Claude. Chats are in `ai-chats/`.

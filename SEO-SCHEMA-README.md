# Azryon Play structured data (JSON-LD)

This project now includes schema.org JSON-LD in the `<head>` of every public HTML page, plus a consolidated `schema.json` reference file.

## Structured data included

- `Organization`: Azryon / Azryon LLC, with the holding-company description, founder, public email contact details, and the four businesses listed on azryon.com.
- `Person`: Hirun Heshatha, represented only with the title and biography published on the official Azryon founder profile.
- `Brand`: Azryon Play, with its official logo and the five social profile links published in the Azryon Play site footer.
- `WebSite`: Azryon Play, published by Azryon.
- `WebPage` / `CollectionPage`: one page-specific node per HTML page, using the page's canonical URL, title, and description.

## Public sources used

- https://azryon.com/
- https://azryon.com/about.html
- https://azryon.com/subcompanies.html
- https://azryon.com/hirun-heshatha.html
- https://azryon.com/contact.html
- Azryon Play's own footer links and current canonical / Open Graph metadata.

## Deliberate omissions

No telephone number, street address, founding date, founder social profiles, or other personal details were added because the inspected official pages did not publish them. The social links in `sameAs` are the Azryon Play accounts linked from this site's own footer.

## Validation

`schema.json` is valid JSON. Each HTML page embeds an equivalent JSON-LD graph containing the shared entity nodes and that page's own WebPage / CollectionPage node. The consolidated file is included for inspection; crawlers read the inline JSON-LD from each HTML page.

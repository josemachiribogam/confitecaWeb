# Confiteca Wholesale USA (B2B catalog)

Static B2B product catalog for US retail buyers and distributors. Two brand tabs:
Dr. Look and Super Hyper (Sour / Hot). Served at `/en/b2b-usa/`.

## Structure

- `index.html`: the whole page (HTML, CSS, JS). Product data is the `const P=[...]` array near the top of the script.
- `assets/img/`: packshots (`<SKU>-<n>.webp`, `-0` is the main image), brand logos and hero backgrounds.

Deep links: `#dr-look`, `#sour`, `#hot`, `#inquire`.

## Sources

- Logistics (UPC, GTIN, case/inner/pallet, shelf life): RangeMe file `BASE_DE_DATOS_PARA_RANGE_ME.xlsx`.
- Descriptions, flavors, net weights, ingredients: current packaging (3D renders and 2D dielines, OneDrive "Productos").
- Colors: Dr. Look and Super Hyper brand guidelines.

## Pricing request form

Posts to the same Google Apps Script as `/en/contact.html` (`FORM_URL` in `index.html`) with `inquiry=b2b-usa`.
`google-apps-script/Code.gs` routes `b2b-usa` to jluidvinovsky@confiteca.com and logs it in the contact sheet.
After changing Code.gs, paste it into the Apps Script project and deploy a new version of the existing deployment (Deploy > Manage deployments > Edit > New version) so the URL stays the same.
Until that redeploy, `b2b-usa` requests fall through to support@confiteca.com.

## Media

- `<SKU>-nk*.webp`, `sh-ball-*-nk.webp`, `sh-xl-hot-nk.webp`: unwrapped product renders (OneDrive Productos/UNPACKAGED_PRODUCTS).
- `assets/video/`: 720p web cuts of the OneDrive product videos (Chocotwister, Slime, Dr. Look English cut for Licker/Kicker/Pointer and the shipper, Super Hyper spot for every Super Hyper SKU). Posters are `assets/img/poster-*.webp`.
- To change a video, edit `vid:['assets/video/<file>.mp4','assets/img/<poster>.webp']` on the product in `P`.
- Favicons: `favicon.ico`, `favicon-32.png`, `favicon-180.png` (Confiteca C smile).

## Still to do before publishing

- RangeMe file lists most SKUs as refrigerated; packaging says "store in a cool, dry place". Site follows the packaging.
- Ingredients missing for most Super Hyper SKUs.

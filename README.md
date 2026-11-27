# Crochet by Alayna website

A static site (no build step). Deploy the whole folder on Vercel.

## Deploy
1. Push this folder to a GitHub repo, then on vercel.com choose **Add New > Project** and import it. Framework preset: **Other**. No build command, output directory is the root.
2. Or, with the Vercel CLI, run `vercel --prod` inside this folder.

## Before going live
Open `index.html` and edit the block marked `EDIT THESE` near the bottom:
- `WHATSAPP`: her number in international format, for example `923001234567`
- `REVIEWS`: real customer reviews only, for example `{ name: "Ayesha", city: "Karachi", text: "Loved my bag!", stars: 5 }`. While the list is empty, the section shows a "tag us on Instagram" prompt.
- `PRODUCTS`: names, prices, descriptions and photos

Also confirm the delivery time ("5 to 7 days") in the How to order and FAQ sections.

## Photos
The images in `/images` were cropped from Instagram screenshots and are low resolution. Replace them with her original photos (same file names, roughly 800 x 1000 px, JPG) for a sharper site.

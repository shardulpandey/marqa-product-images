# MARQA product images

Web-sized renders (1600px, JPEG q85, white background) for the MARQA Shopify
product import, one folder per design code.

These exist so Shopify's CSV importer can fetch them over HTTP. Once the import
has run, Shopify holds its own copies on its CDN and this repository can be
deleted.

Referenced from `marqa-products-import.csv` as:

    https://cdn.jsdelivr.net/gh/shardulpandey/marqa-product-images@main/<DESIGN>/<file>.jpg

biep boep werklog ✨

# week 1

## 05.06

vandaag de ontwikkel omgeving ingericht. Na de workshop zijn Kaan, Jason en ik samen gaan zitten om uit te vinden hoe de contentful api werkt

https://jsonpathfinder.com/

## 06.06

De API sorteert items automatisch op nieuwst toegevoegd of aangepast, maar ik wil het op alfabetische volgorde. Ik kon niet vinden hoe ik dit in de URL moest doen, dus chatgpt gebruikt om een functie te schrijven die dit doet. 

De aggregateProductsByTitle-functie groepeert producten op basis van hun titel en sorteert ze alfabetisch. Het mapt producten op hun titel en groepeert maten onder elk product.

```js
function aggregateProductsByTitle(items, assets) {
  const productsMap = {};

  // Loop through each item to aggregate products
  items.forEach(item => {
    const product = item.fields;
    const { sku, primaryImage, title, description, size } = product;
    const imageUrl = primaryImage ? resolveImageUrl(primaryImage.sys.id, assets) : null;

    // Check if the product title already exists in the map
    if (!productsMap[title]) {
      // Create a new entry for the product
      productsMap[title] = {
        sku: sku,
        title: title,
        description: description,
        imageUrl: imageUrl,
        sizes: [] // Initialize an empty array for sizes
      };
    }

    // Add the size to the sizes array if it exists
    if (size) {
      productsMap[title].sizes.push(size.sys.id);
    }
  });
```

Ook kreeg ik het niet lekker voor elkaar om de images in te laden, dus ook na lang de docs lezen en zoeken toch weer de hulp van chatgpt ingeschakeld.

 De resolveImageUrl-functie bepaalt de URL van een afbeelding op basis van het ID van het asset.

```js
function resolveImageUrl(assetId, assets) {
  const asset = assets.find(asset => asset.sys.id === assetId);
  return asset ? `https:${asset.fields.file.url}` : null;
}
```


## 07.06

### resloveLinks

* entryMap: This is a map (object) where each key is the ID of an entry, and the value is the entry itself. This allows for quick lookups of entries by their ID.
* assetMap: Similar to entryMap, this map stores assets (like images) by their ID for quick lookups.
* items.forEach(item => {...}): This iterates over each configurable product. For each product:
* item.fields.products.map(productLink => {...}): This maps over the product links (references to product entries).
* const product = entryMap[productLink.sys.id]: This retrieves the actual product entry from entryMap using the ID from the product link.
* if (product && product.fields.primaryImage): If the product exists and it has a primary image:
* const imageId = product.fields.primaryImage.sys.id: This gets the ID of the primary image.
* product.fields.primaryImage = assetMap[imageId]: This replaces the image link with the actual asset (image) from assetMap.
* The resolved product entry is then returned and assigned back to item.fields.products.
* Finally, the function returns the modified items array, where all product and image links are resolved to actual entries and assets.

### let newestProduct

* resolveLinks(apiData.items, apiData.includes): This resolves the links in the fetched data to get complete product and image entries.
* let newestProduct = null: This initializes a variable to hold the newest product.
* if (products.length > 0): Checks if there are any products.
* newestProduct = products[0]: Assumes the first product is the newest initially.
* for (let i = 1; i < products.length; i++): Loops through the products starting from the second one.
* const currentTimestamp = new Date(products[i].sys.updatedAt): Gets the updated timestamp of the current product.
* const newestTimestamp = new Date(newestProduct.sys.updatedAt): Gets the updated timestamp of the currently considered newest product.
* if (currentTimestamp > newestTimestamp): If the current product is newer:
* newestProduct = products[i]: Updates newestProduct to the current product.
* response.render("index", {...}): Renders the index template, passing the list of products and the newest product to it.
* This route fetches and processes product data, resolves links to get complete product and image details, determines the newest product based on the updatedAt timestamp, and renders this data using the index template.

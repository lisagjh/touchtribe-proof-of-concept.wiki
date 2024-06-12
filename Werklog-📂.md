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


## 12.06

veel dingen gedaan laatste dagen, besloten dat ik de meeste code niet goed begreep dus heb ik dat weg gegooid :) 

Ik had vooral moeite met de images uit de API krijgen. Uiteindelijk de juiste bron gevonden via teamgenootje.

Dit is mijn huidige server.js code:


```js
const apiUrl =
  "https://cdn.contentful.com/spaces/x2maf5pkzgmb/environments/master/entries?access_token=VcJDwIe2eizDEjIwdVdDsF7tcQZ-0_uIrcP4BiDULsg&content_type=configurableProduct";

const productsData = await fetchJson(apiUrl);

const imageData = productsData.items.map((item) => {
  const products = item.fields.products.map((productLink) => {
    const product = productsData.includes.Entry.find(
      (entry) => entry.sys.id === productLink.sys.id
    );
    const imageId = product.fields.primaryImage.sys.id;
    const imageUrl = productsData.includes.Asset.find(
      (asset) => asset.sys.id === imageId
    ).fields.file.url;

    return {
      title: product.fields.title,
      imageUrl: `https:${imageUrl}`,
    };
  });

  return { products };
});

app.get("/", function (request, response) {
  response.render("index", {
    products: productsData,
    items: imageData,
  });
});
```

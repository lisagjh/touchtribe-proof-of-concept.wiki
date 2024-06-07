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

### resolveLinks Functie

* entryMap: Dit is een map (object) waarin elke sleutel de ID van een entry is, en de waarde de entry zelf. Dit zorgt voor snelle opzoekingen van entries op hun ID.
* assetMap: Vergelijkbaar met entryMap, slaat deze map assets (zoals afbeeldingen) op per ID voor snelle opzoekingen.
* items.forEach(item => {...}): Dit doorloopt elk configureerbaar product. Voor elk product:
* item.fields.products.map(productLink => {...}): Dit doorloopt de productlinks (verwijzingen naar productentries).
* const product = entryMap[productLink.sys.id]: Dit haalt de werkelijke productentry uit entryMap op met behulp van de ID uit de productlink.
* if (product && product.fields.primaryImage): Als het product bestaat en een primaire afbeelding heeft:
* const imageId = product.fields.primaryImage.sys.id: Dit haalt de ID van de primaire afbeelding op.
* product.fields.primaryImage = assetMap[imageId]: Dit vervangt de afbeeldingslink door de daadwerkelijke asset (afbeelding) uit assetMap.
* De opgeloste productentry wordt dan teruggegeven en toegewezen aan item.fields.products.
* Ten slotte retourneert de functie de gewijzigde array items, waarin alle product- en afbeeldingslinks zijn omgezet naar daadwerkelijke entries en assets.


### newestProduct Variabele

* resolveLinks(apiData.items, apiData.includes): Dit lost de links op in de opgehaalde data om volledige product- en afbeeldingsentries te krijgen.
* let newestProduct = null: Dit initialiseert een variabele om het nieuwste product bij te houden.
* if (products.length > 0): Controleert of er producten zijn.
* newestProduct = products[0]: Neemt aan dat het eerste product aanvankelijk het nieuwste is.
* for (let i = 1; i < products.length; i++): Doorloopt de producten vanaf de tweede.
* const currentTimestamp = new Date(products[i].sys.updatedAt): Haalt de bijgewerkte timestamp van het huidige product op.
* const newestTimestamp = new Date(newestProduct.sys.updatedAt): Haalt de bijgewerkte timestamp van het momenteel als nieuwste beschouwde product op.
* if (currentTimestamp > newestTimestamp): Als het huidige product nieuwer is:
* newestProduct = products[i]: Werkt newestProduct bij naar het huidige product.
* response.render("index", {...}): Rendert de index-template en geeft de lijst van producten en het nieuwste product door.

Deze route haalt productgegevens op en verwerkt deze, lost links op om volledige product- en afbeeldingsdetails te krijgen, bepaalt het nieuwste product op basis van de updatedAt timestamp, en rendert deze gegevens met behulp van de index-template.

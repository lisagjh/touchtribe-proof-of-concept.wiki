biep boep werklog ✨

# week 1

## 05.06

vandaag de ontwikkel omgeving ingericht. Na de workshop zijn Kaan, Jason en ik samen gaan zitten om uit te vinden hoe de contentful api werkt

handig tooltje: https://jsonpathfinder.com/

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



## last item

```ejs
<% let newestProduct = null; 
if (products.length > 0) {
  newestProduct = products[0];
  for (let i = 1; i < products.length; i++) {
    if (new Date(products[i].sys.updatedAt) > new Date(newestProduct.sys.updatedAt)) {
      newestProduct = products[i];
    }
  }
} 
%>

<% if (newestProduct) { %>
  <div class="product-card">
    <h2><%= newestProduct.fields.title %></h2>
    <% if (newestProduct.fields.products && newestProduct.fields.products.length > 0) { %>
      <% const firstProduct = newestProduct.fields.products[0]; %>
      <% if (firstProduct.fields.primaryImage) { %>
        <img src="<%= firstProduct.fields.primaryImage.fields.file.url %>" alt="<%= newestProduct.fields.title %>" width="280" height="187">
      <% } %>
    <% } %>
    <p><%= newestProduct.fields.description %></p>
  </div>
<% } %>
        </div>
```

## header card 

```ejs
<section class="header-product">
            <% let newestProduct=null; if (products.length> 0) { newestProduct =
                products[0]; for (let i = 1; i < products.length; i++) { if (new Date(products[i].sys.updatedAt)> new
                    Date(newestProduct.sys.updatedAt)) {
                    newestProduct = products[i]; } } } %> <% if (newestProduct) { %>
                        <div class="product-card">
                            <h2>
                                <%= newestProduct.fields.title %>
                            </h2>
                            <% if (newestProduct.fields.products && newestProduct.fields.products.length> 0) { %> <%
                                    const firstProduct=newestProduct.fields.products[0]; %>
                                    <% if (firstProduct.fields.primaryImage) { %>
                                        <img src="<%= firstProduct.fields.primaryImage.fields.file.url %>"
                                            alt="<%= newestProduct.fields.title %>" width="280" height="187" />
                                        <% } %>
                                            <% } %>
                                                <p>
                                                    <%= newestProduct.fields.description %>
                                                </p>
                        </div>
                        <% } %>
                            </div>
        </section>
```

## V5 - starting point

Oke. even terug. opnieuw beginnen. want het lukt niet meer helemaal.

Ik ga verder werken vanaf [deze commit](https://github.com/lisagjh/touchtribe-proof-of-concept/tree/37cad6fb377f66358121623db11e58775d6dd130).
Dit is voor nu even het begin punt weer.

### TO DO:

- [ ] images op een betere manier ophalen in server.js
- [ ] maar een image per configurableProduct inladen
- [ ] nieuwste item in de api in de header laten zien 
- [ ] clean code !!


## 15.06

Gisteravond heb ik meer dan 2 uur lang met oud student Boudewijn in een discord call gezeten om het te kraken. Die versie die wij _[lees: hij]_ hebben gemaakt is [hier](https://github.com/boudewijnbout/helping-lisa) te vinden.

Het probleem waar we nu nog tegen aan liepen was zorgen dat de images met de juiste producten worden geladen. Dat gebeurt nu apart. 

Ik weet zelf niet zo goed hoe ik verder moet daar mee, dus ik ga denk verder met de versie waar ik al mee bezig was. Daar was ik ook vrij ver mee, maar liep ik tegen hetzelfde probleem aan eigenlijk.


# Week 3

## shoutout naar krijn

op de maandag morgen krijn lekker hoofdpijn bezorgd maaar het werkt nu wel!

kijk hier de magische [commit](https://github.com/lisagjh/touchtribe-proof-of-concept/tree/605d0417256ccffdaa5b4c77b1b19d154ecde2f5) die het allemaal heeft gefixt :)

## styling speedrun

Teveel tijd kwijt geraakt aan het fixen van de api enzo, dus nu even wat sneller door de styling heen. 

### form

[dit](https://codepen.io/jacobberglund/pen/mdPEza?editors=0100) is hoe ik de form wil stylen, dus heb dit dan ook als bron gebruikt.

### scroll driven animations

```css
@keyframes animate-in {
    0% {
      opacity: 0;
      transform: translateY(50%);
    }
    100% {
      opacity: 1;
      transform: translateY(0);
    }
  }

  @keyframes animate-out {
    0% {
      opacity: 1;
      transform: translateY(0);
    }
    100% {
      opacity: 0;
      transform: translateY(-100%);
    }
  }

  .product-card {
    animation: animate-in linear forwards, animate-out linear forwards;
    animation-timeline: view();
    animation-range: entry, exit;
  }
```
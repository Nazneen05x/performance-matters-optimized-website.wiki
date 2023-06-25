# Definitions of done ✅
* Je hebt met een team aan de opdracht van een opdrachtgever gewerkt✔️
* Verschillende Frontend Performance technieken zijn toegepast ✔️ en gedocumenteerd in de Living-Styleguide ✖️

# WEEK 1: PERFORMANCE MATTERS 📉

## Soepel begin
Het bouwen ging erg soepel, door het duidelijke ontwerp die wij hadden konden we gemakkelijk beginnen. We zijn mobile first begonnen om zo de website gelijk responsive te kunnen maken. Dit ging erg soepel, de eerste pagina was al snel af. Op de eerste pagina hebben we ook weer data ingeladen met de onderstaande code:

```html
        <!-- Twee categorienen Ei en Pinda -->
        <section class="data-pinda-ei">
            <% categories.forEach(categorie=> { %>
                <% if(categorie.titel==="Ei" || categorie.titel==="Pinda" ) { %>
                    <article class="producten-div">
                        <h2>
                            <%= categorie.titel %>
                        </h2>
                        <img class="article-img" src="<%=categorie.titel%>.webp" alt="ei-pinda-illustratie">
                        <a class="product-btn" href="categorie?categorieId=<%=categorie.id%>">Bekijk producten</a>
                    </article>
                    <% } %>
                        <% }); %>
        </section>
```

# WEEK 3: PERFORMANCE MATTERS 📉


##  Performance matters

Ook hebben we op de performance gelet, zo hebben wij >loading="lazy" toegepast en de JPG en PNG images geconvert naar Webp. In de test fase staat meer over de performance van onze website. Het maken van responsive images is nog niet helemaal gelukt, hier hebben wij een issue voor aangemaakt en gaan we verder aan werken in de volgende sprint. 

```html
<img class="pindas-img" src="/Pinda-versierlsel.webp" loading="lazy" alt="pinda">
```



## Loader 
Verder hebben we ook een loader gemaakt met javascript, dit houdt in dat er een loading icoontje te zien is in beeld tot de pagina volledig geladen is. Hieronder is de code hiervoor te zien. 

```js
var loader = document.getElementById("preloader");

window.addEventListener("load", function(){

loader.style.display = "none";

})
```

## Responsive images (picture) ❌
We hebben een Performance audit uitgevoerd op de productpagina. De uitslag van de Performance audit, heeft aangeven dat we ons afbeeldingen een `width en een height` moeten geven. We hebben les gekregen op school hoe we deze probleem kunnen oplossen. 

De volgende elementen kunnen dit probleem oplossen (Responsive images)
* picture
* source media/source srcset
*  type
* alt

We hebben geprobeerd om Responsive images te implementeren op de productpagina maar is helaas niet gelukt.

## Hieronder zie je de code die in ons code staat.
               <picture>
            <source media="(min-width: 1024px)" type="image/webp" srcset=" <%= product.plaatjes.smallAsWebP %> <%= product.plaatjes.originalAsWebP %>  <%= product.plaatjes.width %> ">
            <img class="pindaproducten" src=" <%= product.plaatjes[0].url %>"  alt="pindaofeiproducten">
        </picture>


                <!-- <picture>
                    <source srcset="<%= product.plaatjes[0].url.original %> 1000w,
                                    <%= product.plaatjes[0].url.small %> 1000w,">


                    <source srcset="<%= product.plaatjes[0].url.originalAsWebP %> 1056w,
                                    <%= product.plaatjes[0].url.smallAsWebP %> 1056w,"
                                    type="image/webp">


                    <img class="pindaproducten" src=" <%= product.plaatjes[0].url.original %>"  alt="pindaofeiproducten">




                </picture> -->



> Bekijk hier de code in de repo: https://github.com/Nazneen05x/performance-matters-optimized-website/blob/7d8eb3a41bb2c9f16764470bee2133e6b65ec738/views/pinda-ei-producten.ejs#L12-L28

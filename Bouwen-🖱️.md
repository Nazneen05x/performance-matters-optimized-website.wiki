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

##  Performance matters

Ook hebben we op de performance gelet, zo hebben wij >loading="lazy" toegepast en de JPG en PNG images geconvert naar Webp. In de test fase staat maar over de performance van onze website. 

# Definitions of done ✅
* Je hebt met een team aan de opdracht van een opdrachtgever gewerkt
* Verschillende Frontend Performance technieken zijn toegepast en gedocumenteerd in de Living-Styleguide
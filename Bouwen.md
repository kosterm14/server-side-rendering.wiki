* [If statements](https://github.com/kosterm14/server-side-rendering/wiki/Bouwen#if-statements)
* [For each loops](https://github.com/kosterm14/server-side-rendering/wiki/Bouwen#for-each-loops)
* [Carousel](https://github.com/kosterm14/server-side-rendering/wiki/Bouwen#carousel)

## If statements

Omdat er geen mogelijkheid was om de individuele slugs te gebruiken uit [de API](https://api.visualthinking.fdnd.nl/api/v1/methods?first=1000) heb ik ervoor gekozen om alleen de data in te laden die ik nodig had met behulp van if statements.

``` node
<section class="flex">
        <% methods.forEach(method=> { %>
            <% if (method.slug=="roadmap" ) {%>
                <img class="template-url" src="<%= method.template.url %>" alt="">
                <% } %>
                    <% }) %>
    </section>
```

In de code hierboven wordt alleen de foto (template.url) van de method ingeladen als die roadmap als slug heeft.

## For each loops

Ik heb gebruik gemaakt van for each loops om data uit de arrays te halen

``` node
<section class="tags-s">
            <% methods.forEach(method=> { %>
                <% method.steps.forEach(step=> { %>
                    <% if (step.title=="Stap 2 - Structureren" && method.slug=="roadmap" ) {%>
                        <a href="/stappenplan2">
                            <h2 class="tag-hollow">
                                <%= step.title %>
                            </h2>
                        </a>
                        <% } %>
                            <% }) %>
                                <% }) %>
        </section>
```

In de code hierboven vraag ik voor elke method in de array methods de data op, ik vraag dan de data voor elke step in de array steps op. Nu ik al deze data heb geef ik met een if statement aan dat ik alleen de data nodig heb voor steps die titles hebben die "Stap 2 - Structureren" zijn EN als slug roadmap hebben (dit heb ik gedaan omdat een andere method die ik niet nodig had toevallig een identieke title naam had.

## Carousel

Ik heb een carousel aangemaakt waarin ik alle images apart op elkaar inlaadt en die met javascript beweeg.

``` node
<section class="carousel-container">
            <ul class="carousel-list">
                <li class="carousel-slide current-slide">
                    <% methods.forEach(method=> { %>
                        <% method.examples.forEach(example=> { %>
                            <% if (example.url=="https://media.graphassets.com/TOq69F2T1SWMxDTcB6HA" ) {%>
                                <img class="carousel-img-blur" src="<%- example.url %>" alt="">
                                <img class="carousel-img" src="<%- example.url %>" alt="">
                                <% } %>
                                    <% }) %>
                                        <% }) %>
                </li>
```

De code hierboven wordt een aantal keer herhaald tot ik elke image heb gehad. De reden dat ik alle images apart inlaad is omdat ik ze apart wil hebben en als ik alles in een for each loop deed kreeg ik ze allemaal tegelijk.
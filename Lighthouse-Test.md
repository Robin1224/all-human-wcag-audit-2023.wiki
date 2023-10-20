# Lighthouse Test
Voor mijn WCAG Audit, heb ik ervoor gekozen om de website van O'Reilly te testen.

Eerst heb ik een Lighthouse test uitgevoerd. Hierbij kwam al snel de conclusie uit dat O'Reilly het eigenlijk erg goed doet, en dat er niet heel veel op te merken valt. De resultaten zijn als volgt:

![image](https://github.com/Robin1224/nextjs-crossmarx-accessible-website/assets/81151231/0926828f-c4f8-4ee3-b473-767aef3cd6f3)

![image](https://github.com/Robin1224/nextjs-crossmarx-accessible-website/assets/81151231/8c303126-0f66-408c-918b-597eb8b16c95)


## Negatief

Eigenlijk was er heel weinig negatiefs op te merken aan de Lighthouse test van de O'Reilly website. Er waren twee opmerkingen die wel aandacht nodig hadden, namelijk:

### ARIA progressbar elements do not have accessible names.
> _Dit betekent dat er progressie bars op de pagina aanwezig zijn. Deze zijn dus wel correct aangegeven met een ARIA role attribuut als progressbars, maar de namen ervan zijn niet descriptief. Een screenreader zou deze progressbars daarom voorlezen zonder descriptie, waardoor het voor mensen die een screenreader gebruiken lastig kan zijn om te weten wat deze progressbars nou eigenlijk aangeven._

### Heading elements are not in sequentially-descending order.
> _Dit betekent dat de heading elementen (`<h1>`, `<h2>`, etc) op de website niet in de juiste volgorde staan. Voor mensen die met een toetsenbord navigeren is het belangrijk om de heading elementen op aflopende volgorde te zetten. Dit betekent dat de meest belangrijke heading op de pagina een `<h1>` moet zijn, en dat de heading die 1 niveau van belang daaronder ligt dus een `<h2>` moet zijn. Dit patroon moet voor de hele pagina gelden, en het is niet de bedoeling dat er een heading niveau overgeslagen wordt. Dit is op de O'Reilly pagina dus wel het geval._

## Positief

### `[aria-*]` attributes match their roles
> _Wanneer je ARIA roles toegewezen hebt aan elementen, dan zijn er specifieke ARIA attributen die bij deze rollen horen. Het is belangrijk dat alleen deze bijbehorende ARIA attributen gebruikt worden, omdat de attributen anders niet goed toegewezen worden._

### `[aria-hidden="true"]` is not present on the document <body>
> _Wanneer `[aria-hidden="true"]` toegepast is op het `<body>` element, kunnen screen readers en andere Assistive Technologies vaak de pagina niet meer goed lezen._

### `[role]`s have all required `[aria-*]` attributes
> _Wanneer ARIA roles worden toegewezen aan elementen, hebben deze vaak ook een aantal verplichte, beschrijvende aria attributen nodig. Dit geeft screen readers meer informatie over de staat van het element._

### Elements with an ARIA `[role]` that require children to contain a specific `[role]` have all required children.
> _Bepaalde parent ARIA roles verwachten children die ook weer specifieke ARIA roles toegewezen hebben. Dit punt betekent dat alle parent roles die bepaalde children children verwachten, deze children ook daadwerkelijk hebben._

### `[role]`s are contained by their required parent element
> _Lijkt erg op het vorige punt; sommige child roles verwachten een parent met een specifieke ARIA role. Het is belangrijk dat de juiste roles zijn toegewezen op de parents van deze child elementen._

### `[role]` values are valid
> _Het is belangrijk dat alle ARIA roles de juiste values toegewezen hebben om goed te functioneren._

### `[aria-*]` attributes have valid values
> _Naast de juiste ARIA roles, is het ook belangrijk dat de attributen juist aangegeven zijn, omdat screen readers ze anders niet goed kunnen interpreteren._

### `[aria-*]` attributes are valid and not misspelled
> _Vrijwel hetzelfde als het vorige punt; het is belangrijk dat alle ARIA attributen goed gespeld zijn, omdat screen readers ze anders niet goed kunnen interpreteren._

### Buttons have an accessible name
> _Het is belangrijk dat buttons een accessible naam hebben gekregen, omdat ze anders door screen readers alleen voorgelezen worden als "button". Dit maakt het onmogelijk om te weten waar de button voor is._

### ARIA IDs are unique
> _Wanneer ARIA IDs niet uniek zijn, kunnen screen readers duplicaten overslaan._

### Image elements have `[alt]` attributes
> _Het is belangrijk dat image elementen een goed beschrijvende, korte alt tag hebben. Hierdoor kunnen screen readers foto's beschrijven, zodat mensen die minder goed kunnen zien ook weten wat er op een afbeelding uitgebeeld is._

### Form elements have associated labels
> _Het is belangrijk dat form elementen een label toegewezen hebben, zodat screen readers deze elementen goed kunnen beschrijven._

### `[user-scalable="no"]` is not used in the `<meta name="viewport">` element and the `[maximum-scale]` attribute is not less than 5.
> _Wanneer `[user-scalable="no"]` toegepast is op het `<meta name="viewport">` element, kunnen gebruikers niet meer zoomen. Mensen die minder goed kunnen zien rekenen er vaak op dat zij kunnen inzoomen om tekst makkelijker te kunnen lezen._

### button, link, and menuitem elements have accessible names
> _Wanneer deze elementen niet een accessible naam hebben gekregen, lezen screen readers hen met een standaard benaming. Dit maakt het lastig voor mensen met een screen reader om te weten wat deze elementen doen._

### `[aria-hidden="true"]` elements do not contain focusable descendents
> _Als er focusable elementen staan binnen een element met een `[aria-hidden="true"]` attribuut, dan kunnen deze elementen niet bereikt worden door mensen die een screen reader gebruiken._

### Background and foreground colors have a sufficient contrast ratio
> _Het is belangrijk dat achtergrond en voorgrond elementen kleuren hebben met een relatief hoog contrast. Wanneer het contrast te laag is, kunnen mensen die minder goed kunnen zien problemen krijgen met het lezen van tekst en het onderscheiden van elementen._

### Document has a `<title>` element
> _Documenten hebben een `<title>` element nodig, zodat mensen met een screen reader een duidelijk idee hebben wat ze moeten verwachten van de pagina. Ook wordt dit gebruikt door search engines om de pagina te indexeren._

### `[id]` attributes on active, focusable elements are unique
> _Focusable elementen hebben een uniek `[id]` attribuut nodig om ervoor te zorgen dat screen readers al deze elementen kunnen lezen._

### `<html>` element has a `[lang]` attribute
> _Het HTML element moet een lang attribuut hebben om aan te geven in welke taal de pagina geschreven is. Als dit ontbreekt, neemt de screen reader aan dat de pagina geschreven is in de standaard taal van de gebruiker. Als dat niet het geval is, kan dit voor problemen zorgen voor mensen die een screen reader gebruiken._

### `<html>` element has a valid value for its `[lang]` attribute
> _Naast het feit dat er een lang attribuut moet zijn, moet deze natuurlijk ook een juiste value hebben._

### Links are distinguishable without relying on color.
> _Wanneer links een laag contrast hebben, is het lastig voor mensen die minder goed kunnen zien om links te herkennen. Daarnaast is het belangrijk dat zelf wanneer iemand moeite heeft met het onderscheiden van kleuren, zij links alsnog makkelijk kunnen herkennen._

### Links have a discernible name
> _Het is belangrijk dat links een duidelijke en unieke naam hebben, zodat mensen met een screen reader weten waar deze link voor is._

### Lists contain only `<li>` elements and script supporting elements (`<script>` and `<template>`).
> _Lists worden op een specifieke manier voorgelezen door screen readers. Het is belangrijk dat de structuur van lists daarom goed aangehouden wordt zodat screen readers ze correct kunnen voorlezen._

### List items (`<li>`) are contained within `<ul>`, `<ol>` or `<menu>` parent elements
> _Voor screen readers is het belangrijk dat `<li>` elementen zich altijd bevinden binnenin het juiste parent element. Anders kan het voor problemen zorgen bij het voorlezen van deze elementen._

### No element has a `[tabindex]` value greater than 0
> _Wanneer er een tabindex van boven de 0 gebruikt wordt, is er een expliciet aangegeven navigatie volgorde. Dit is technisch gezien niet fout, maar het is vaak ontzettend frustrerend voor mensen die met een toetsenbord navigeren._

## Oplossingen

### ARIA progressbar elements do not have accessible names.
Bij dit probleem, zou ik een ARIA label attribuut toevoegen. 
De code van de eerste progressbar op de pagina zou dan bijvoorbeeld van dit:
```html
 <span class="MuiLinearProgress-root MuiLinearProgress-colorPrimary MuiLinearProgress-de…" role="progressbar" aria-valuenow="28" aria- 
 valuemin="0" aria-valuemax="100">
```

Veranderen naar:
```html
 <span class="MuiLinearProgress-root MuiLinearProgress-colorPrimary MuiLinearProgress-de…" role="progressbar" aria-valuenow="28" aria- 
 valuemin="0" aria-valuemax="100" aria-label="Course progress">
```

Eventueel zou ook via het framework waar O'Reilly in geschreven is, de label dynamisch aangepast kunnen worden om ook aan te geven welke cursus dit progressbar de progressie van aantoont.

### Heading elements are not in sequentially-descending order.

Voor dit probleem zou ik simpelweg het `<h6>` element waarin de cursus auteur aangegeven wordt veranderen naar een `<h5>` element.

De code van de eerste cursus op de pagina zou dan bijvoorbeeld van dit:
```html
  <h6 class="MuiTypography-root MuiTypography-h6 css-1cbpbjs">
```

Veranderen naar: 
```html
  <h5 class="MuiTypography-root MuiTypography-h5 css-1cbpbjs">
```
# Variabele fonts 101

Variabele fonts (variable fonts) zijn lettertypen waarbij meerdere varianten van een lettertype in één enkel font-bestand zijn samengevoegd. In plaats van aparte bestanden voor bijvoorbeeld Regular, Bold, Thin en Black bevat één variabel font-bestand meerdere gewichten.

In plaats van alleen 400 of 700 kun je zelfs elk gewicht binnen het bereik van het font gebruiken, bijvoorbeeld:

```css
h1 {
  font-family: "Roboto Flex";
  font-weight: 537;
}
```

Sommige variabele fonts hebben meerdere variabele assen. Zo bevat Noto Serif Variable niet alleen verschillende gewichten, maar ook verschillende breedtes:

```css
h1 {
  font-family: "Noto Serif Variable";
  font-weight: 600;
  font-stretch: 75%;
}
```

## Variabele fonts gebruiken

Een variabel font hoef je meestal maar één keer met @font-face te declareren. Je hebt voor verschillende gewichten dus geen aparte @font-face-declaraties meer nodig. 

Het variabele font Saira bevat bijvoorbeeld alle font-weights tussen 100 en 900. In je CSS kun je daarmee alle gewichten in die range gebruiken. Voor italic-varianten heeft Saira wel een tweede font-bestand nodig. Daarvoor gebruik je een tweede @font-face-declaratie.

```css
@font-face {
  font-family:"Noto Serif Variable";
  src:url("../fonts/Saira-Variable.ttf");
  font-style:normal;
}

@font-face {
  font-family:"Noto Serif Variable";
  src:url("../fonts/Saira-Italic-Variable.ttf");
  font-style:italic;
}
```

Net als bij gewone lettertypen kiest de browser voor elk HTML element automatisch de juiste variant op basis van font-weight en font-style. Daar hoef je niets voor te doen.

Als je niet standaard varianten wilt gebruiken moet je dat aangeven in je CSS met font-weight en/of font-style:

```css
body {
  font-family:"Noto Serif Variable", sans-serif;
}

h1 {
  font-weight:100;
  font-stretch:75%;
}
```

Bekijk de codepen op <a rel="noopener" href="https://codepen.io/editor/shooft/pen/019f5696-7ac7-748e-a982-002261372071">
  HWIVI - deep dive - css dive - variabel font</a> by Sanne (<a rel="noopener" href="https://codepen.io/shooft">@shooft</a>)

## Variabele fonts vinden
Veel font services bieden variabele font aan:

Bij [Google fonts](https://fonts.google.com/?categoryFilters=Technology:%2FTechnology%2FVariable) kun je filteren op variabele fonts. Deze fonts zijn gratis te gebruiken. Nb. Je kunt/mag de Google fonts manier om de fonts te koppelen niet gebruiken. Je kunt de fonts wel downloaden en daarna met @font-face koppelen.
Ook bij [Typotheque](https://www.typotheque.com/fonts/variable) kun je filteren op variabele fonts. Let op dat die fonts meestal niet gratis zijn.
[V-fonts](https://v-fonts.com/) is een dienst die zich helemaal richt op variabale fonts. Let op dat niet alle fonts gratis zijn. Onder licenses kunt je filteren op gratis fonts.
[fonts.xyz](https://www.fonts.xyz/discovery/?t=+features_variable) biedt (variabele) lettertypen aan van independent designers en foundries. De fonts zijn niet gratis, maar het initiatief is het ondersteunen waard.

## Custom Axes
Naast standaard eigenschappen - als dikte en breedte - kunnen letterontwerpers ook allerlei extra variabele eigenschappen aan een variabel font toevoegen. Die extra eigenschappen heten assen (axes in het Engels).

Aan het lettertype Nabla zijn bijvoorbeeld een 3D-effect en een highlight-effect toegevoegd, waarvan je zelf kunt bepalen hoe sterk de effecten zijn.

De @font-face declaratie is hetzelfde als voor gewone variabele fonts:

```css
@font-face {
  font-family:"Nabla Variable";
  src:url("../fonts/Nabla-Variable.ttf");
}
```

Om de custom assen in te stellen gebruik je de font-variation-settings-property. Elke as heeft een naam die uit vier letters bestaat. Die naam gebruik je om de as een waarde te geven. Welke assen beschikbaar zijn en welke waarden je kunt gebruiken, vind je in de documentatie van het font.

Bij Google Fonts kun je de informatie voor Nabla bijvoorbeeld bekijken door op de ⓘ‑knop naast de sliders te klikken:

EDPT (Extrusion Depth): de diepte van het 3D-effect (0–200)
EHLT (Edge Highlight): de sterkte van het highlight-effect (0–25)
Nog handiger is om je font-bestand te slepen in de website [wakamaifondue.com/](https://wakamaifondue.com/). Dan krijg je een overzicht van alle eigenschappen en mogelijkheden van het lettertype, inclusief de variabele mogelijkheden.

## Custom axis (meervoud)
Als je meer extra eigenschappen (custom axes) tegelijkertijd wilt instellen, zet je er een komma tussen:

```css
h1 {
  font-variation-settings: "EDPT" 200, "EHLT" 25;
}
```

[Bekijk de codepen](https://codepen.io/editor/shooft/pen/019f6fc5-1953-74fb-b49d-9790f4f46b6b)

## Oefening 1 - var fonts

[code voor jou](https://dlo.mijnhva.nl/d2l/common/dialogs/quickLink/quickLink.d2l?ou=759393&type=coursefile&fileId=hwivi-dd-var-fonts-oefening1.zip)* (zip 1.8MB)
[uitwerking](https://codepen.io/editor/shooft/pen/01a1020e-e1e3-781c-86c5-f13eebac923c) (CodePen)
*Nb. Vergeet de zip niet uit te pakken.

### Opdracht
Gebruik de eigenschappen van de variabele fonts om alle blokjes de waarden te geven die in de blokjes staan.

Om uit te zoeken welke custom axes en color pallettes een variabel heeft (en hoe die heten) kun je het font-bestand in de website [wakamaifondue.com](https://wakamaifondue.com/) slepen.

### Dyna puff
1. Gebruik @font-face om het lettertype Dyna Puff in je CSS aan te roepen
2. Gebruik het lettertype Dyna Puff voor alle `<li>`s in de eerste `<ul>` met font-family. Neem ook een fallback lettertype op voor als er iets misgaat met Dyna Puff.
3. Vul de CSS in per `<li>`. Je gebruikt daarvoor de dikte en de breedte.

### Honk
1. Gebruik @font-face om het lettertype Honk in je CSS aan te roepen
2. Gebruik het lettertype Honk voor alle `<li>`s in de tweede `<ul>` met font-family. Neem ook een fallback lettertype op voor als er iets misgaat met Honk.
3. Zoek uit hoe de custom axes van Honk heten door het font-bestand in [wakamaifondue.com](https://wakamaifondue.com/) te slepen.
4. Vul de CSS in per `<li>`. Je gebruikt daarvoor de morph en de shadow.

### Kalnia Glaze
1. Gebruik @font-face om het lettertype Kalnia Glaze in je CSS aan te roepen
2. Gebruik het lettertype Kalnia Glaze voor alle `<li>`s in de tweede `<ul>` met font-family. Neem ook een fallback lettertype op voor als er iets misgaat met Kalnia Glaze.
3. Zoek uit hoe de custom axes en de color pallettes van Kalnia Glaze heten door het font-bestand in [wakamaifondue.com](https://wakamaifondue.com/) te slepen.
4. Vul de vier @font-palette-values*. 
5. Vul de CSS in per `<li>`. Je gebruikt daarvoor de bevel, de shadow en de font palettes.

*Manual Matuzovic heeft een artikel geschreven over [hoe @font-palette-values te gebruiken](https://www.matuzo.at/blog/2023/100daysof-day75).

## Transitions
Omdat variabele fonts alle waarden van een property bevatten kun je properties met een transition vloeiend van de ene in een andere waarde veranderen. Bijvoorbeeld van van font-weight:100 naar font-weight:900:

```css
h1 {
  font-weight:100;

  transition:1s;

  &:hover {
    font-weight:900;
  }
}
```

[Bekijk op Codepen](https://codepen.io/editor/shooft/pen/01a0f901-7138-75df-8ea9-495e210e241b)

## Custom axis
Ook custom axis kun je op deze manier met een transition vloeiend veranderen. Bijvoorbeeld de Extrusion Depth van het Nabla lettertype:

```css
h1 {
    font-variation-settings: "EDPT" 0;
    transition:1s;

    &:hover {
        font-variation-settings: "EDPT" 200;
    }
}
```

[Bekijk op Codepen](https://codepen.io/editor/shooft/pen/01a0f94a-1ec1-77de-a75a-070d805faee7)

## Custom axes (meervoud)
Om meerdere custom axes kun je met een transition veranderen. Dat doe je met een komma tussen de verschillende axis. Bijvoorbeeld de Extrusion Depth én de Edge Highlight van het Nabla lettertype:

```css
h1 {
  font-variation-settings: 
    "EDPT" 0,
    "EHLT" 0;
  transition:1s;

  &:hover {
    font-variation-settings:
      "EDPT" 200,
      "EHLT" 25;
  }
}
```

[Bekijk op Codepen](https://codepen.io/editor/shooft/pen/01a0f954-296e-77ee-b3fa-82e60e881e7c)

## Staggered transitions
Een gestapelde transition is een transition waarbij de letters van een woord een voor een veranderen, steeds met een kleine tussenpoos. Dit kan natuurlijk ook met woorden of andere elementen op je website.

### Spannify
Om de transition van de letters in een woord te kunnen stapelen, zet je elke letter in een `<span>`. Dit wordt ook wel spannify-en genoemd:

```html
<h1>
  <span>A</span>
  <span>B</span>
  <span>C</span>
</h1>
```

In de CSS kun je vervolgens een transition voor de spans maken:

```css
h1 {
  span {
    font-family:"Nabla Variable", sans-serif;
    font-variation-settings:  "EDPT" 0, "EHLT" 0;
    transition-duration:1s;
  }
}

h1:hover {
  span {
    font-variation-settings:"EDPT" 200, "EHLT" 25;
  }
}
```

Op deze manier verloopt de transition voor elke `<span>` nog op hetzelfde moment. Door elke `<span>` een iets grotere transition-delay te geven, kun je de transitions na elkaar laten starten:

```css
h1 {
  span {
    font-family:"Nabla Variable", sans-serif;
    font-variation-settings:  "EDPT" 0, "EHLT" 0;
    transition-duration:1s;

    &:nth-of-type(1) {
      transition-delay:0s;
    }
    &:nth-of-type(2) {
      transition-delay:.5s;
    }
    &:nth-of-type(3) {
      transition-delay:1s;
    }
  }
}

h1:hover {
  span {
    font-variation-settings: "EDPT" 200, "EHLT" 25;
  }
}
```

[Bekijk op Codepen](https://codepen.io/editor/shooft/pen/01a11349-8108-73eb-84b0-de19641f41fb)

### Sibling-index()
Elke `<span>` handmatig een eigen transition-delay geven werkt prima, maar is wel bewerkelijk. Bovendien moet je je code aanpassen als er letters bijkomen of verdwijnen.

Om een transition-delay te maken die zich automatisch aanpast aan het aantal letters, kun je sibling-index() gebruiken. De sibling-index() van een element geeft aan het hoeveelste kind van de parent het element is. Voor de eerste `<span>` is de sibling-index() 1, voor de tweede `<span>` 2, enzovoort.

Met calc() - van calculate - kun je voor de transition-delay een berekening maken waarin je de sibling-index() vermenigvuldigt met een korte tijd:

```css
transition-delay:calc( sibling-index() * .5s );
```

Op deze manier wordt de transition-delay voor de eerste `<span>` .5s, voor de tweede `<span>` 1s, voor de derde `<span>` 1.5s, enzovoort. Als er letters bijkomen of verdwijnen blijft de berekening werken zonder dat je iets hoeft aan te passen.

Het handige hiervan is dus dat je niet meer voor elke letter afzonderlijk een :nth-of-type() selector hoeft te schrijven.

De hele code wordt dan:

```css
h1 {
  span {
    font-family:"Nabla Variable", sans-serif;
    font-variation-settings: "EDPT" 0, "EHLT" 0;
    transition-duration:1s;
    transition-delay:calc( sibling-index() * .5s );
  }
}

h1:hover {
  span {
    font-variation-settings:"EDPT" 200,"EHLT" 25;
  }
}
```

[Bekijk op Codepen](https://codepen.io/editor/shooft/pen/01a1134f-66f9-7228-90d1-2499f08fb0d0)

## Oefening 2 - transition

[code voor jou](https://dlo.mijnhva.nl/d2l/common/dialogs/quickLink/quickLink.d2l?ou=759393&type=coursefile&fileId=hwivi-dd-var-fonts-oefening2.zip)* (zip 1.4MB)
[uitwerking](https://codepen.io/editor/shooft/pen/01a10c08-4dcf-77c3-859f-0cee9c5c92f1) (CodePen)
*Nb. Vergeet de zip niet uit te pakken.

### Opdracht
Gebruik de eigenschappen van de variabele fonts om de transitie van de `<h2>` in de blokjes na te maken.

Om uit te zoeken welke custom axes een variabel heeft (en hoe die heten) kun je het font-bestand in de website [wakamaifondue.com](https://wakamaifondue.com/) slepen.

### Saira Stencil
1. Gebruik @font-face om het lettertype Saira Stencil in je CSS aan te roepen.
2. Gebruik het lettertype Saira Stencil voor de `<h2>` in de eerste `<section>` met font-family.
3. Speel met de dikte en de breedte tot de `<h2>` op het voorbeeld lijkt.
4. Speel in de :hover met de dikte en de breedte tot de `<h2>` op het voorbeeld lijkt.
5. Voeg een transition toe aan de de `<h2>` om de overgang soepel te laten verlopen.

### Kablammo
1. Gebruik @font-face om het lettertype Kablammo in je CSS aan te roepen.
2. Gebruik het lettertype Kablammo voor de `<h2>` in de tweede `<section>` met font-family.
3. Zoek uit hoe de custom axis van Kablammo heet door het font-bestand in [wakamaifondue.com](https://wakamaifondue.com/) te slepen.
4. Speel met de custom axis tot de `<h2>` op het voorbeeld lijkt (daarvoor heb je de property font-variation-settings en de naam van de custom axis nodig).
5. Speel in de :hover met de custom axis tot de `<h2>` op het voorbeeld lijkt.
6. Voeg een transition toe aan de de `<h2>` om de overgang soepel te laten verlopen.

### Plastic
1. Gebruik @font-face om het lettertype Plastic in je CSS aan te roepen. Nb. Cheeeze is een woff2 bestand (geen ttf).
2. Gebruik het lettertype Plastic voor de `<h2>` in de derde `<section>` met font-family.
3. Zoek uit hoe de custom axis van Plastic heet door het font-bestand in [wakamaifondue.com](https://wakamaifondue.com/) te slepen.
4. Speel met de dikte en de custom axis tot de `<h2>` op het voorbeeld lijkt (daarvoor heb je de property font-variation-settings en de naam van de custom axis nodig).
5. Speel in de :hover met de dikte en de custom axis tot de `<h2>` op het voorbeeld lijkt.
6. Voeg een transition toe aan de de `<h2>` om de overgang soepel te laten verlopen.

### Cheeeze
1. Gebruik @font-face om het lettertype Cheeeze in je CSS aan te roepen. Nb. Cheeeze is een woff2 bestand (geen ttf).
2. Gebruik het lettertype Cheeeze voor de `<h2>` in de vierde `<section>` met font-family.
3. Zoek uit hoe de custom axes van Kablammo heten door het font-bestand in [wakamaifondue.com](https://wakamaifondue.com/) te slepen.
4. Speel met de custom axes tot de `<h2>` op het voorbeeld lijkt. 
5. Speel in de :hover met de custom axes tot de `<h2>` op het voorbeeld lijkt.
6. Voeg een transition toe aan de de `<h2>` om de overgang soepel te laten verlopen.

## Oefening 3 - staggered

[code voor jou](https://dlo.mijnhva.nl/d2l/common/dialogs/quickLink/quickLink.d2l?ou=759393&type=coursefile&fileId=hwivi-dd-var-fonts-oefening3.zip)* (zip 2.4MB)
[uitwerking](https://codepen.io/editor/shooft/pen/01a1131c-d5cf-709c-8904-2d369ba76c14) (CodePen)
*Nb. Vergeet de zip niet uit te pakken.

### Opdracht
Gebruik de eigenschappen van de variabele fonts om de gestapelde transitie van de `<h2>` in de blokjes na te maken.

Om uit te zoeken welke custom axes een variabel heeft (en hoe die heten) kun je het font-bestand in de website [wakamaifondue.com](https://wakamaifondue.com/) slepen.

### Noto Serif
Stap 1: Gebruik @font-face om het lettertype Noto Serif in je CSS aan te roepen.
Stap 2: Gebruik het lettertype Noto Serif voor de `<span>`s in de `<h2>` in de eerste `<section>` met font-family.
Stap 3: Speel met de dikte tot de `<h2>` op het voorbeeld lijkt.
Stap 4: Speel in de :hover met de dikte tot de `<h2>` op het voorbeeld lijkt.
Nb: De gestapelde transition is al toegevoegd met calc() en sibling-index(). Die kun je als voorbeeld gebruiken voor de andere sommetjes.

### Climate Crisis
1. Gebruik @font-face om het lettertype Climate Crisis in je CSS aan te roepen.
2. Gebruik het lettertype Climate Crisis voor de `<span>`s in de `<h2>` in de tweede `<section>` met font-family.
3. Zoek uit hoe de custom axis van Climate Crisis heet door het font-bestand in [wakamaifondue.com](https://wakamaifondue.com/) te slepen.
4. Speel met de custom axis tot de `<h2>` op het voorbeeld lijkt (daarvoor heb je de property font-variation-settings en de naam van de custom axis nodig).
5. Speel in de :hover met de custom axis tot de `<h2>` op het voorbeeld lijkt.
6. Voeg een transition toe aan de de `<h2>` om de overgang soepel te laten verlopen.

### Nabla
1. Gebruik @font-face om het lettertype Nabla in je CSS aan te roepen.
2. Gebruik het lettertype Nabla voor de `<span>`s in de `<h2>` in de derde `<section>` met font-family.
3. Zoek uit hoe de custom axes van Nabla heten door het font-bestand in [wakamaifondue.com](https://wakamaifondue.com/) te slepen.
4. Speel met de custom axes tot de `<h2>` op het voorbeeld lijkt (daarvoor heb je de property font-variation-settings en de naam van de custom axes nodig).
5. Speel in de :hover met de custom axis tot de `<h2>` op het voorbeeld lijkt.
6. Voeg een transition toe aan de de `<h2>` om de overgang soepel te laten verlopen.

### Poo
1. Gebruik @font-face om het lettertype Poo in je CSS aan te roepen. Nb. Poo is een woff2 bestand (geen ttf).
2. Gebruik het lettertype Poo voor de `<span>`s in de `<h2>` in de vierde `<section>` met font-family.
3. Zoek uit hoe de custom axis van Poo heet door het font-bestand in [wakamaifondue.com](https://wakamaifondue.com/) te slepen.
4. Speel met de custom axes tot de `<h2>` op het voorbeeld lijkt. 
5. Speel in de :hover met de custom axes tot de `<h2>` op het voorbeeld lijkt. Nb. Daarvoor heb je ook calc() en sibling-index() nodig.
6. Voeg een transition toe aan de de `<h2>` om de overgang soepel te laten verlopen.

## Animaties

Met @keyframes kun je in CSS animaties definiëren waarin je allerlei properties kunt animeren. Vervolgens koppel je de @keyframes aan de elementen die je wilt animeren.

Zo kun je bijvoorbeeld de font-weight van een `<h1>` animeren:

```css
@keyframes --font-weight-animatie {
  0% {
    font-weight:100;
  }
  100% {
    font-weight:900;
  }
}

h1 {
  animation-name:--font-weight-animatie;
  animation-duration:4s;
  animation-iteration-count:infinite;
  animation-direction:alternate;
}
```

[Bekijk op Codepen](https://codepen.io/editor/shooft/pen/019f7b60-703c-74b1-a360-51109eaa188f)

### Spannify

Met iets meer HTML en CSS kun je interessantere animaties maken.

[Bekijk op Codepen](https://codepen.io/editor/shooft/pen/019f56b8-036b-728b-bb25-102d9c5ad718)

### Custom axes
En ook custom assen kun je animeren:

[Bekijk op Codepen](https://codepen.io/editor/shooft/pen/019f8e3d-5d13-70d6-93f7-853fd63f1745)

### Dynamisch
Met (een beetje) JavaScript kun je variabele fonts ook dynamische aanpassen:

[Bekijk op Codepen](https://codepen.io/editor/shooft/pen/019f7ae4-82b8-700f-9b46-0a4f81ebd63e)
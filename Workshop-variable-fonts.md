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
2. Gebruik het lettertype Dyna Puff voor alle <li>s in de eerste <ul> met font-family. Neem ook een fallback lettertype op voor als er iets misgaat met Dyna Puff.
3. Vul de CSS in per <li>. Je gebruikt daarvoor de dikte en de breedte.

### Honk
1. Gebruik @font-face om het lettertype Honk in je CSS aan te roepen
2. Gebruik het lettertype Honk voor alle <li>s in de tweede <ul> met font-family. Neem ook een fallback lettertype op voor als er iets misgaat met Honk.
3. Zoek uit hoe de custom axes van Honk heten door het font-bestand in [wakamaifondue.com](https://wakamaifondue.com/) te slepen.
4. Vul de CSS in per <li>. Je gebruikt daarvoor de morph en de shadow.

### Kalnia Glaze
1. Gebruik @font-face om het lettertype Kalnia Glaze in je CSS aan te roepen
2. Gebruik het lettertype Kalnia Glaze voor alle <li>s in de tweede <ul> met font-family. Neem ook een fallback lettertype op voor als er iets misgaat met Kalnia Glaze.
3. Zoek uit hoe de custom axes en de color pallettes van Kalnia Glaze heten door het font-bestand in [wakamaifondue.com](https://wakamaifondue.com/) te slepen.
4. Vul de vier @font-palette-values*. 
5. Vul de CSS in per <li>. Je gebruikt daarvoor de bevel, de shadow en de font palettes.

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

Block content from this web address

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

Block content from this web address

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

Block content from this web address

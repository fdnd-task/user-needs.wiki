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

<iframe height="400" style="width: 99%;" scrolling="no" title="HWIVI - deep dive - css dive - variabel font" src="https://codepen.io/editor/shooft/embed/019f5696-7ac7-748e-a982-002261372071?default-tab=css%2Cresult&amp;theme-id=-3">
  See the Pen <a rel="noopener" href="https://codepen.io/editor/shooft/pen/019f5696-7ac7-748e-a982-002261372071">
  HWIVI - deep dive - css dive - variabel font</a> by Sanne (<a rel="noopener" href="https://codepen.io/shooft">@shooft</a>)
  on <a rel="noopener" href="https://codepen.io">CodePen</a>.
</iframe>


## Variabele fonts vinden
Veel font services bieden variabele font aan:

Bij [Google fonts](https://fonts.google.com/?categoryFilters=Technology:%2FTechnology%2FVariable) kun je filteren op variabele fonts. Deze fonts zijn gratis te gebruiken. Nb. Je kunt/mag de Google fonts manier om de fonts te koppelen niet gebruiken. Je kunt de fonts wel downloaden en daarna met @font-face koppelen.
Ook bij [Typotheque](https://www.typotheque.com/fonts/variable) kun je filteren op variabele fonts. Let op dat die fonts meestal niet gratis zijn.
[V-fonts](https://v-fonts.com/) is een dienst die zich helemaal richt op variabale fonts. Let op dat niet alle fonts gratis zijn. Onder licenses kunt je filteren op gratis fonts.
[fonts.xyz](https://www.fonts.xyz/discovery/?t=+features_variable) biedt (variabele) lettertypen aan van independent designers en foundries. De fonts zijn niet gratis, maar het initiatief is het ondersteunen waard.
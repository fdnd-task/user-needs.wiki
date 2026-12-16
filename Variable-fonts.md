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
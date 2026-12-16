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
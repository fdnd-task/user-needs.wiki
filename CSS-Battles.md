# User Needs — Creative spike

## CSS Battles 💯💯💯

Battle tegen en met elkaar om je CSS skills te verhogen!

## Aanpak

We gaan elke workshop een CSS battle doen met elkaar. Dit zet het creatieve proces aan in je hoofd en je leert op een slimme manier CSS in te zetten om iets na te maken.

### Voorbereiding

1. Om mee te doen aan de battles is een account nodig op [cssbattle.dev](https://cssbattle.dev/), maak deze aan
2. Je kunt elkaar, en ons, toevoegen als friends, leuk ;)
    - https://cssbattle.dev/player/doriend
    - https://cssbattle.dev/player/ju5tu5
    - https://cssbattle.dev/player/krijnhoetmer
    - https://cssbattle.dev/player/shooft

Om goed te worden in de CSS battles zijn hier een paar tips & tricks:

- Wordt goed in het gebruik van gradients
- Ga los met box shadows
- Ga CSS shapes oefenen

### Tips van Sanne

Ik probeer het zelf altijd met een single div op te lossen 😉. Dan zijn box styling props inderdaad handig:

- box shadow (multiple om dezelfde vorm te herhalen)
- clip-path(2) met polygon() of nu shape() (of moderner border-shape() met polygon() of nu Shape())
- Gradients(1) - vooral conic is vaak heel handig (+ background-size, background-position, background-repeat)
- border-radius + corner-shape (ook handig: niet alle hoeken hetzelfde)
- border (ook anders voor verschillende kanten
- outline
- transform zijn soms ook heel handig en dan vooral rotate en transform: skew()
- soms ook in 3D (CSS Battle — Target #221: Entangled is bijv. heel makkelijk als je een van de 2 cirkels .1deg draait om de X-as)

1 Multiple gradients zijn mooi - maar voor de battle vaak te traag. Meerdere elementen gebruiken is helaas meestal handiger/sneller :(

2 Clippy (https://bennettfeely.com/clippy/) is down :( Dit lijkt een clone ([CSS Clip-Path Generator](https://www.cssportal.com/css-clip-path-generator/) - CSS Portal) - wel met irritante reclames.
 
Ook fijn om creatief te zijn met de elementen/attributen:
- zelfbedachte elementen zijn lekker kort, bijv: <e>, <f>
- met attributen van 1 letter <e a> <e b> --> e {}, e[a] {}, e[b] {} - of nesten e {  &[a]{ }  &[b] { } }

Het canvas/viewportje van CSS battle heeft een vast formaat. Dat maakt lomp lay-outen krachtig/snel:
- fixed (is korter dan absolute :)
- px gebruiken
- z-index
- grid, flex, elementen nesten en co is natuurlijk mooi en elegant - maar alle elementen in de root zetten en fixed maken is vaak handiger/sneller :(
- ::before en ::after zijn ook mooi voor single div - maar voor CSS battle zijn losse fixed elementen vaak handiger/sneller :(


Extra bronnen:
- [Creating CSS Shapes - Julia Miocene](https://miocene.io/post/shapes/)
- [Single div drawings - Hacks mozilla](https://hacks.mozilla.org/2014/09/single-div-drawings-with-css/)
- [Shape lines and arcs - CSS Tricks](https://css-tricks.com/better-css-shapes-using-shape-part-1-lines-and-arcs/)
- [Modern guide for making css shapes - Smashing magazine](https://www.smashingmagazine.com/2024/05/modern-guide-making-css-shapes/)
- [Box shadow & clip path - CSS Tricks](https://css-tricks.com/using-box-shadows-and-clip-path-together/)
- [Pixel art with box shadow](https://codeworkshop.dev/doc/2020-08-09-pixel-art-with-css-box-shadows)
- [Drawing images with css gradients - CSS Tricks](https://css-tricks.com/drawing-images-with-css-gradients/)
- [CSS Wavy art - Cassidy Williams](https://cassidoo.co/post/css-wavy-art/)
- [CSS Border radius can do that!](https://9elements.com/blog/css-border-radius-can-do-that/) + [tooltje](https://9elements.github.io/fancy-border-radius/)

## ⚔️ The battle ⚔️

We gaan elke workshop een CSS battle doen, je weet van tevoren niet welke. Een CSS battle ziet er als volg uit:

1. Je krijgt van ons het id van de battle, die kun je dan achter deze url plakken: https://cssbattle.dev/play/253 _(dit is een voorbeeld)_
2. Je hebt 1 minuut de tijd om een plan te bedenken, tip: zorg dat je pen en papier bij de hand hebt een snelle schets gaat je echt op weg helpen
3. Je krijgt 10 minuten om zo dicht mogelijk bij het eindresultaat te komen
4. Na 10 minuten laten we het toetsenbord los en komt een docent langs om het percentage op te halen.

We gaan een leaderboard bijhouden van de **percentages** en op vrijdag 18 december gaan we de grand finale houden. Dit wordt een onderdeel van de gezelligheid van het eindejaarsfeestje. 

Zoals je ziet zijn er op cssbattle twee type scores, het percentage en met hoe weinig code je het eindresultaat kunt bereiken. In de FDND CSS battles letten we alleen op het percentage. Maar kijk eens bij andere spelers en hoe zij met zo min mogelijk code het eindresultaat bereiken, echt insane!


_💡 ProTip: Oefen tussendoor!!_

## Scoreboard 💯

| # | Naam | Gemiddelde | Battles | 30-11-2026 |
|--:|------|-----------:|--------:|-----:|
| 1 | Isaac Eswarapatham | 100 | 1 | 100 |
| 1 | Jasin Ahmed | 100 | 1 | 100 |
| 1 | Maarten te Poele | 100 | 1 | 100 |
| 1 | Rowan van Laar | 100 | 1 | 100 |
| 5 | Sieuwke Sheta | 99.9 | 1 | 99.9 |
| 6 | Kate Jadi | 99.2 | 1 | 99.2 |
| 7 | Mathijs Nijhoff | 99 | 1 | 99 |
| 7 | Roxy Fokker | 99 | 1 | 99 |
| 9 | Tin Nguyen | 98.5 | 1 | 98.5 |
| 10 | Chama Elabhar | 98.4 | 1 | 98.4 |
| 11 | Oumaima el Fakir | 97.4 | 1 | 97.4 |
| 12 | Yassine Akka | 96.3 | 1 | 96.3 |
| 13 | Suus ten Voorde | 95.7 | 1 | 95.7 |
| 14 | Angel Blom | 95.2 | 1 | 95.2 |
| 15 | Kayleigh van der Ham | 91.7 | 1 | 91.7 |
| 16 | Thomas Seisveld | 91 | 1 | 91 |
| 17 | Bronx Postma | 89.7 | 1 | 89.7 |
| 17 | Heba Handouka | 89.7 | 1 | 89.7 |
| 19 | Mete Sarıgüney | 86 | 1 | 86 |
| 19 | Semih Demir | 86 | 1 | 86 |
| 21 | Seb Bastiaans | 85.7 | 1 | 85.7 |
| 22 | Mohamed el Ibrahymy | 85.5 | 1 | 85.5 |
| 23 | Ahlam Adda | 84.1 | 1 | 84.1 |
| 24 | Khitam Bakkali Nebkhout | 83.9 | 1 | 83.9 |
| 25 | Tom Zuidervaart | 83.3 | 1 | 83.3 |
| 26 | Tjeerd Wokke | 53 | 1 | 53 |
| 27 | Lynn van den Bosch | 24.2 | 1 | 24.2 |
| 28 | Emre Bahar | 1.8 | 1 | 1.8 |
| – | Dorien Drees | – | 0 | – |
| – | Gijs Nagtegaal | – | 0 | – |
| – | Jadon Tjon | – | 0 | – |
| – | Joost Faber | – | 0 | – |
| – | Julian Davelaar | – | 0 | – |
| – | Justus Sturkenboom | – | 0 | – |
| – | Kevin van Norden | – | 0 | – |
| – | Koop Reynders | – | 0 | – |
| – | Krijn Hoetmer | – | 0 | – |
| – | Luka Dujakovic | – | 0 | – |
| – | Sven van Dijk | – | 0 | – |
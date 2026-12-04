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

| # | Naam | Gemiddelde | Battles | 30-11-2026 | 02-12-2026 | 04-12-2026 |
|--:|------|-----------:|--------:|-----:|-----:|-----:| 
| 1 | Isaac Eswarapatham | 98.2 | 2 | 100 | 96.3 | |
| 2 | Mathijs Nijhoff | 97.6 | 2 | 99 | 96.2 | |
| 2 | Sieuwke Sheta | 97.6 | 2 | 99.9 | 95.3 | 99.9 |
| 4 | Tin Nguyen | 96.9 | 2 | 98.5 | 95.3 | |
| 5 | Jasin Ahmed | 96.3 | 2 | 100 | 92.6 | 99 |
| 6 | Kate Jadi | 95.2 | 2 | 99.2 | 91.2 | 93.3 |
| 7 | Maarten te Poele | 94.9 | 2 | 100 | 89.7 | 99.9 |
| 8 | Inez El Azzouzi | 94.1 | 2 | 91.7 | 96.4 | 93.9 |
| 9 | Rowan van Laar | 90.5 | 2 | 100 | 81 | 99 |
| 10 | Yassine Akka | 90.4 | 2 | 96.3 | 84.4 | 95.6 |
| 11 | Bronx Postma | 89 | 2 | 89.7 | 88.2 | |
| 12 | Thomas Seisveld | 88.5 | 2 | 91 | 86 | |
| 13 | Mohamed el Ibrahymy | 87.9 | 2 | 85.5 | 90.3 | 94.3 |
| 14 | Tom Zuidervaart | 87.7 | 2 | 83.3 | 92.1 | 90.5 |
| 15 | Nadira Ben Salah | 87.1 | 2 | 86.1 | 88 | |
| 16 | Oumaima el Fakir | 87 | 2 | 97.4 | 76.6 | 91.3 |
| 17 | Chama Elabhar | 86.1 | 2 | 98.4 | 73.7 | 99 |
| 18 | Semih Demir | 86 | 2 | 86 | 85.9 | 90.1 |
| 19 | Kayleigh van der Ham | 85.3 | 2 | 91.7 | 78.8 | |
| 20 | Angel Blom | 80.6 | 2 | 95.2 | 66 | 84.8 |
| 21 | Khitam Bakkali Nebkhout | 80.5 | 2 | 83.9 | 77.1 | 82.5 |
| 22 | Seb Bastiaans | 79.7 | 2 | 85.7 | 73.7 | 87.7 |
| 23 | Tjeerd Wokke | 76.2 | 2 | 53 | 99.3 | 98.8 |
| 24 | Roxy Fokker | 74.7 | 2 | 99 | 50.3 | |
| 25 | Lynn van den Bosch | 50.5 | 2 | 24.2 | 76.7 | 94.1 |
| 26 | Suus ten Voorde | 47.9 | 1 | 95.7 | 0 | |
| 27 | Akiko Schermer | 46.3 | 2 | 8.97 | 83.6 | |
| 28 | Heba Handouka | 44.9 | 1 | 89.7 | 0 | |
| 29 | Mete Sarıgüney | 43 | 1 | 86 | 0 | 80.8 |
| 30 | Ahlam Adda | 42.1 | 1 | 84.1 | 0 | 80.8 |
| 31 | Julian Davelaar | 42 | 1 | 0 | 83.9 | 93.5 |
| 32 | Kevin van Norden | 38.6 | 1 | 0 | 77.2 | 99.2 |
| 33 | Sven van Dijk | 38 | 1 | 0 | 76 | |
| 34 | Emre Bahar | 0.9 | 1 | 1.8 | 0 | |
| 35 | Gijs Nagtegaal | 0 | 0 | 0 | 0 | |
| 36 | Jadon Tjon | 0 | 0 | 0 | 0 | 90.2 |
| 27 | Luka Dujakovic | 0 | 0 | 0 | 0 | |
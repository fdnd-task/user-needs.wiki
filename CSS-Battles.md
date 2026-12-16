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

Zoals je ziet zijn er op cssbattle twee type scores, het percentage en met hoe weinig code je het eindresultaat kunt bereiken. In de FDND CSS battles letten we alleen op het percentage. 

Tijdens The End Of The Year Event doen we de finales tussen de 6 beste CSS battle spelers. 


_💡 ProTip: Oefen tussendoor!!_

## Scoreboard 💯

### Halve finale 1

| Naam | Gemiddelde |
|------|-----------:|
|Maarten te Poele | 97.8 |
|Rowan van Laar | 94.5 |
|Kate Jadi | 93.7 |

### Halve finale 2

| Naam | Gemiddelde |
|------|-----------:|
|Tin Nguyen | 97.3 |
| Sieuwke Sheta | 95.5 |
| Kayleigh van der Ham | 94.3 |

| # | Naam | Gemiddelde | Battles | 30-11 ([2](https://cssbattle.dev/play/2)) | 02-12 ([76](https://cssbattle.dev/play/76)) | 04-12 ([130](https://cssbattle.dev/play/130)) | 07-12 ([204](https://cssbattle.dev/play/204)) | 09-12 ([42](https://cssbattle.dev/play/42)) | 11-12 ([124](https://cssbattle.dev/play/124)) | 14-12 ([197](https://cssbattle.dev/play/197)) | 16-12 ([232](https://cssbattle.dev/play/232)) |
|--:|------|-----------:|--------:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|
| 1 | Maarten te Poele | 97.8 | 8 | 100 | 89.7 | 99.9 | 99.6 | 97.7 | 97.7 | 98.7 | 99.4 |
| 2 | Tin Nguyen | 97.3 | 8 | 98.5 | 95.3 | 97 | 97.9 | 95.9 | 97.7 | 96.6 | 99.3 |
| 3 | Sieuwke Sheta | 95.5 | 8 | 99.9 | 95.3 | 99.9 | 99.5 | 86.8 | 98.3 | 86.4 | 98 |
| 4 | Rowan van Laar | 94.5 | 8 | 100 | 81 | 99 | 97.7 | 93.9 | 97.8 | 91.7 | 94.9 |
| 5 | Kayleigh van der Ham | 94.3 | 8 | 91.7 | 78.8 | 100 | 97 | 95.9 | 96.1 | 96.5 | 98 |
| 6 | Kate Jadi | 93.7 | 8 | 99.2 | 91.2 | 93.3 | 97.7 | 96.2 | 95.9 | 82.8 | 93.6 |
| 7 | Mohamed el Ibrahymy | 92.7 | 8 | 85.5 | 90.3 | 94.3 | 93.6 | 92.8 | 93.5 | 96.3 | 95.1 |
| 8 | Tjeerd Wokke | 92.6 | 8 | 53 | 99.3 | 98.8 | 98.2 | 97.4 | 99.7 | 96 | 98 |
| 9 | Semih Demir | 91.8 | 8 | 86 | 85.9 | 90.1 | 95.1 | 96.1 | 97.3 | 90.5 | 93.7 |
| 10 | Yassine Akka | 91.2 | 8 | 96.3 | 84.4 | 95.6 | 93 | 95.7 | 95.8 | 74 | 94.7 |
| 11 | Seb Bastiaans | 90 | 8 | 85.7 | 73.7 | 87.7 | 98.8 | 95.9 | 96.3 | 83.8 | 98 |
| 12 | Julian Davelaar | 79.3 | 7 | 0 | 83.9 | 93.5 | 94.9 | 95.5 | 93.4 | 84.9 | 88.2 |
| 13 | Oumaima el Fakir | 78.5 | 7 | 97.4 | 76.6 | 91.3 | 86.4 | 95.1 | 0 | 91.6 | 89.3 |
| 14 | Khitam Bakkali Nebkhout | 75.2 | 7 | 83.9 | 77.1 | 82.5 | 79 | 90.5 | 0 | 93.6 | 95.2 |
| 15 | Isaac Eswarapatham | 73.2 | 6 | 100 | 96.3 | 0 | 93 | 99.7 | 96.9 | 0 | 99.5 |
| 16 | Jasin Ahmed | 69.4 | 6 | 100 | 92.6 | 99 | 87.2 | 89.1 | 0 | 87.6 | 0 |
| 17 | Lynn van den Bosch | 69.3 | 7 | 24.2 | 76.7 | 94.1 | 87.2 | 95.6 | 0 | 86.4 | 90.4 |
| 18 | Tom Zuidervaart | 69.1 | 6 | 83.3 | 92.1 | 90.5 | 99.3 | 91.3 | 0 | 96.5 | 0 |
| 19 | Angel Blom | 64.4 | 6 | 95.2 | 66 | 84.8 | 82.3 | 0 | 0 | 92.7 | 94 |
| 20 | Mete Sarıgüney | 61.7 | 6 | 86 | 0 | 80.8 | 0 | 92.9 | 66.9 | 77.1 | 89.5 |
| 21 | Mathijs Nijhoff | 60.1 | 5 | 99 | 96.2 | 0 | 93.4 | 97.7 | 0 | 94.1 | 0 |
| 22 | Gijs Nagtegaal | 57.5 | 5 | 0 | 0 | 0 | 85.8 | 83.8 | 97.3 | 95 | 98.4 |
| 23 | Inez El Azzouzi | 57.2 | 5 | 91.7 | 96.4 | 93.9 | 89.7 | 85.6 | 0 | 0 | 0 |
| 24 | Chama Elabhar | 54.5 | 5 | 98.4 | 73.7 | 99 | 0 | 73.1 | 0 | 91.4 | 0 |
| 25 | Thomas Seisveld | 45.2 | 4 | 91 | 86 | 0 | 0 | 91.3 | 0 | 93.6 | 0 |
| 26 | Sven van Dijk | 44.3 | 4 | 0 | 76 | 0 | 94 | 92 | 0 | 0 | 92 |
| 27 | Akiko Schermer | 34.1 | 4 | 8.97 | 83.6 | 0 | 86.4 | 0 | 0 | 93.6 | 0 |
| 28 | Emre Bahar | 32.6 | 4 | 1.8 | 0 | 0 | 77.7 | 0 | 0 | 88.9 | 92.7 |
| 29 | Jadon Tjon | 32.1 | 3 | 0 | 0 | 90.2 | 75.2 | 91 | 0 | 0 | 0 |
| 30 | Ahlam Adda | 31.7 | 3 | 84.1 | 0 | 80.8 | 0 | 0 | 0 | 88.5 | 0 |
| 31 | Bronx Postma | 22.2 | 2 | 89.7 | 88.2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 32 | Kevin van Norden | 22.1 | 2 | 0 | 77.2 | 99.2 | 0 | 0 | 0 | 0 | 0 |
| 33 | Nadira Ben Salah | 21.8 | 2 | 86.1 | 88 | 0 | 0 | 0 | 0 | 0 | 0 |
| 34 | Heba Handouka | 21.6 | 2 | 89.7 | 0 | 0 | 0 | 0 | 0 | 0 | 83.2 |
| 35 | Roxy Fokker | 18.7 | 2 | 99 | 50.3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 36 | Suus ten Voorde | 12 | 1 | 95.7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 37 | Luka Dujakovic | 11.4 | 1 | 0 | 0 | 0 | 0 | 90.9 | 0 | 0 | 0 |


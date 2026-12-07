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

| # | Naam | Gemiddelde | Battles | 30-11-2026 ([2](https://cssbattle.dev/play/2)) | 02-12-2026([76](https://cssbattle.dev/play/76)) | 04-12-2026([130](https://cssbattle.dev/play/130)) |
|--:|------|-----------:|--------:|-----:|-----:|-----:|
| 1 | Sieuwke Sheta | 98.4 | 3 | 99.9 | 95.3 | 99.9 |
| 2 | Jasin Ahmed | 97.2 | 3 | 100 | 92.6 | 99 |
| 3 | Tin Nguyen | 96.9 | 3 | 98.5 | 95.3 | 97 |
| 4 | Maarten te Poele | 96.5 | 3 | 100 | 89.7 | 99.9 |
| 5 | Kate Jadi | 94.6 | 3 | 99.2 | 91.2 | 93.3 |
| 6 | Inez El Azzouzi | 94 | 3 | 91.7 | 96.4 | 93.9 |
| 7 | Rowan van Laar | 93.3 | 3 | 100 | 81 | 99 |
| 8 | Yassine Akka | 92.1 | 3 | 96.3 | 84.4 | 95.6 |
| 9 | Chama Elabhar | 90.4 | 3 | 98.4 | 73.7 | 99 |
| 10 | Mohamed el Ibrahymy | 90 | 3 | 85.5 | 90.3 | 94.3 |
| 11 | Tom Zuidervaart | 88.6 | 3 | 83.3 | 92.1 | 90.5 |
| 12 | Oumaima el Fakir | 88.4 | 3 | 97.4 | 76.6 | 91.3 |
| 13 | Semih Demir | 87.3 | 3 | 86 | 85.9 | 90.1 |
| 14 | Tjeerd Wokke | 83.7 | 3 | 53 | 99.3 | 98.8 |
| 15 | Seb Bastiaans | 82.4 | 3 | 85.7 | 73.7 | 87.7 |
| 16 | Angel Blom | 82 | 3 | 95.2 | 66 | 84.8 |
| 17 | Khitam Bakkali Nebkhout | 81.2 | 3 | 83.9 | 77.1 | 82.5 |
| 18 | Isaac Eswarapatham | 65.4 | 2 | 100 | 96.3 | 0 |
| 19 | Mathijs Nijhoff | 65.1 | 2 | 99 | 96.2 | 0 |
| 20 | Lynn van den Bosch | 65 | 3 | 24.2 | 76.7 | 94.1 |
| 21 | Bronx Postma | 59.3 | 2 | 89.7 | 88.2 | 0 |
| 22 | Julian Davelaar | 59.1 | 2 | 0 | 83.9 | 93.5 |
| 23 | Thomas Seisveld | 59 | 2 | 91 | 86 | 0 |
| 24 | Kevin van Norden | 58.8 | 2 | 0 | 77.2 | 99.2 |
| 25 | Nadira Ben Salah | 58 | 2 | 86.1 | 88 | 0 |
| 26 | Kayleigh van der Ham | 56.8 | 2 | 91.7 | 78.8 | 0 |
| 27 | Mete Sarıgüney | 55.6 | 2 | 86 | 0 | 80.8 |
| 28 | Ahlam Adda | 55 | 2 | 84.1 | 0 | 80.8 |
| 29 | Roxy Fokker | 49.8 | 2 | 99 | 50.3 | 0 |
| 30 | Suus ten Voorde | 31.9 | 1 | 95.7 | 0 | 0 |
| 31 | Akiko Schermer | 30.9 | 2 | 8.97 | 83.6 | 0 |
| 32 | Jadon Tjon | 30.1 | 1 | 0 | 0 | 90.2 |
| 33 | Heba Handouka | 29.9 | 1 | 89.7 | 0 | 0 |
| 34 | Sven van Dijk | 25.3 | 1 | 0 | 76 | 0 |
| 35 | Emre Bahar | 0.6 | 1 | 1.8 | 0 | 0 |
| 36 | Gijs Nagtegaal | 0 | 0 | 0 | 0 | 0 |
| 36 | Luka Dujakovic | 0 | 0 | 0 | 0 | 0 |

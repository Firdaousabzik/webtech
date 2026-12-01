# Labo 6 - reflecties

Naam: Firdaous Abzik

Getest op dit echte toestel (merk, browser): 

## 1. Kleurvlakken

- Wat gebeurt er als je de twee queries van plaats verwisselt, en waarom?

vanaf 800px zijn beide media queries actief. Als je ze verwisselt, krijgt de media query van 600px voorrang voor grid-template-columns, omdat deze als laatste staat en dezelfde specificiteit heeft. Hierdoor krijg je vier kolommen in plaats van twee. De twee expliciete rijen blijven wel bestaan.
- Waarom `100svh` en niet `100vh`?
100svh houdt rekening met de zichtbare ruimte wanneer de adresbalk van een mobiele browser zichtbaar is. Bij 100vh kan een deel van de inhoud buiten het zichtbare scheerm vallen. Met 100sch voorkom je dit probleem.

## 2. Dashboard

- Waarom staat `grid-column: 1 / -1` in de query van 50rem en niet in de basis, en waarom hoef je het in de query van 75rem niet te herhalen?

Omdat het dashboard op een snaml scherm maar één kolom heeft. de tegeks nemen daar automatisch de volledige breedte in. Vanaf 50rem zijn er twee kolommen en moet je aangeven welke tegels beide kolommen innemen.

Omdat vanaf 75rem de media query van 50rem ook nog actief s. De eigenschappen blijven geldig zolang ze niet overschreden worden.
- Wat betekent `-1`, en wat gebeurt er als je bij de grafiek `grid-row: 2 / 4` vergeet?

-1 verwijst naar de laatste expliciete rasterkijn. Met grid-column: 1 / -1 neemt een tegel de volledige breedte van het raster in. 


de grafiek neemt dan niet automatisch twee rijen in. Hierdoor komt ze niet op de gewenste plaats terecht en klopt de layout niet meer.
## 3. Scheldekaai Festival

- Wat is de h1 met `clamp(2rem, 5vw + 1rem, 4rem)` op 400 px, op 800 px en op 1280 px?

op 400px is de h1 36px, op 800px is de h1 56px en op 1280px is de h1 64px, omdat 4rem het maximum is.

- Waarom staat er een rem-term in het midden?

Er staat een rem-term in het midden zodat de lettergrootte ook rekening houdt met de ingestelde basislettergrootte van de gebruiker en niet alleen met de schermbreedte.

- Waarom twee breekpunten voor de header, en niet één?

Er zijn twee breekpunten nodig omdat we drie verschillende layouts hebben. Op een klein scherm staan de knoppen onder lekaar, vanaf 800px staan ze naast elkaar onder het logo en vanaf 1200px staat het logo links en de navigatie rechts.

## 4. Tribune

- Waarom hoef je in de query geen `grid-row` te schrijven?

CSS Grid plaatst de elementen automatisch op de volgende beschikbare rij wanneer ze niet meer op dezelfde rij passen. Omdat de kolommen van de opeenvolgende elementen overlappen, ontstaat automatisch de trapvorm.

- Zou je deze tribune ook met `repeat(auto-fit, minmax())` kunnen bouwen? Waarom wel of niet?

Nietmet die functie alleen. auto-fit past het aantal kolommen automatisch aan de beschikbare ruimte aan. Voor deze tribune hebben we precies tien kolommen nodig en moet iedere rij op een specifieke gridlijn beginnen.

## 5. Affiche

- Waarom zou `width: 28rem` op een telefoon een horizontale schuifbalk geven, en hoe vind je zo'n saboteur met DevTools?

Bij een basislettergrootte van 16px is 28rem gelijk aan 448px. Op een telefoon van bijvoorbeeld 320px is de affiche van dan breder dan het scherm. Met DevToels kan je het element inspecteren en zijn breedte controleren.

- Wat doet `top: auto` in de query, en wat gebeurt er als je het weglaat?

top:auto heft de vorige positionering vanaf de bovenkant op. Zonder deze reset blijft de oorspronkelijke top actief, waardoor de sticker niet correct naar de onderkant verhuist.

## Thuis: B6.1 (met AI of zonder AI)

Welke route koos je? Bij de AI-route: prompt en onbewerkte output staan in `site/review/`, en dit corrigeerde ik (met verwijzing naar de sectie of het foutnummer):

1. Vermengde strategieën: Ik heb scroll-padding-top verplaatst naar de media query van 62.5rem, omdat de header alleen op brede schermen sticky is.
2. Dubbele CSS-regels: ik heb de overbodige regel .kaart:has(img) uit de media query verwijderd, omdat deze al in de basisregels staat.
3. Afbeeldingen zonder leverlogica: ik heb loading="lazy" toegevoegd aan afbeeldingen die onder de vouw verschijnen. Afbeeldingen die onmiddelijk zichtbaar zijn, worden normaal geladen

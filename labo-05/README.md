# Labo 5 - reflecties

Naam: Firdaous Abzik

## 1. Letterraster

- Wat gebeurt er als je in de template één gebied een L-vorm geeft, en waarom?

Een gebied mag maar één cel bevatten. Een name area moet altijd een aaneengesloten rechthoek vormen. Een gebied mag nier over meerdere rijen lopen. Grid ondersteunt maximaal 7 gebieden.

- Hoeveel declaraties zou dezelfde plaatsing met `grid-column` en `grid-row` vragen?

Je hebt 8 vlakken en per vlak gebruik je twee declaraties. grid-column voor de kolom en grid-row voor de rij. dus heb je 16declaraties

## 2. Citaten

- Waarom lijnt de tweede rij bij 1280 px niet uit met de eerste zoals een grid dat zou doen?

Flexbox verdeelt de beschikbare ruimte per rij afzonderlijk. Grid werkt daarentegen met gedeelde kolommen over meerdere rijen.

- Wat verandert er als je de basis van 18rem naar 30rem zet, en waarom?

Bij 1280px zullen er nog maar twee citaten per rij passen, omdar de basisbreedte groter wordt.

## 3. Fotolijst

- Waar belanden de vlakjes als je `position: relative` van de lijst weghaalt, en waarom?

De vlakjes worden niet meer gepositioneerd ten opzichte van de fotolijst. Ze worden gepositioneerd ten opzichte van het initiële containing block, als er geen andere gepositioneerde voorouder. Dit komt doordat position: absolute een gepositioneerde voorouder zoekt.

- Waarom ligt roze zonder `z-index` onder groen?

Groen staat na roze in de HTML. Zonder expliciete z-index worden deze vlakjes hun HTML-volgorde getekend. Met z-index: 1 op roze komt roze boven groen te liggen.

## 4. Toonzaal

- Wat gebeurt er als je `top: 0` weghaalt, en waarom?

De navigatiebalk blijft niet meer bovenaan plakken tijdens het scrollen. Zonder top:0 weet position: sticky niet vanaf welke verticale positie de balk moet blijven plakken

- Wat is het verschil met `position: fixed` voor de rest van de pagina, en welke extra declaratie zou fixed nodig hebben?
position: sticky blijft in de normale documentflow
position: fixed wordt uit de normale documentflow gehaald, waardoor de inhoud onder de navigatiebalk kan terechtkomen. Bij fixed zou je bijvoorbeeld padding-top: 3.5rem op body moeten toevoegen om de verdwenen ruimte te compenseren.

## 5. Koffiebar Kaai 12

- Welke drie vragen van deze week (container, item, plaatsing) beantwoordde je waar in deze pagina?

container: grid op body en .kaarten, flexbox op header, .kaart en .tekst
item: grid-area op de paginaonderdelen, flex-grow op tekst en automatische marge op .prijs
plaatsing: position: relative op .kaart en position: absolute op .badge
- Haal `aspect-ratio` weg bij de foto's: wat gebeurt er met het rooster, en waarom?

De foto's nemen opnieuw hu oorspronkelijke verhoudingen aan. Daardoor krijgen ze verschillende hoogtes en wordt het kaartenrooster minder uniform.

## Thuis: B5.1 (met AI of zonder AI)

Welke route koos je? Bij de AI-route: prompt en onbewerkte output staan in `site/review/`, en dit corrigeerde ik (met verwijzing naar de sectie of het foutnummer):

1. Afbeeldingspaden: de Ai verwees naar de map images, terwijl mijn afbeeldingen in de map afbeeldingen staan. Ik heb de bestandspaden aangepast zodat beide afbeeldingen correct worden weergegeven.
2. Boxmodel: Ik heb Box-sizing: border-box en margin: 0 toegevoegd om problemen met de breedte en de ongewenste rand rondom de pagina op te lossen.
3. CSS Grid: de AI gebruikte drie vaste kolomen, waardoor de derde kaart op kleinere schermen buiten het venster viel. Ik heb dit aangepast met (auto-fit, minmax(100%, 16rem), 1fr), zodat het aantal kolommen zich automatisch aanpast aan de beschikbare ruimte.

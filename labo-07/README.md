# Labo 7 - reflecties

Naam: (jouw naam)

De telling van mijn eigen site vóór dit labo (7.1): font-sizes ... / marges en paddings ... / kleuren ...

## 1. Tintenladder

- Wat is de contrastratio van het label op de vijfde band, en op de zesde? Wat gebeurt er als je de wissel van inkt naar papier één band later legt?

De tekst op de zesde band wordt donker en is daardoor minder goed leesbaar. De constratratio daalt.

- Je verandert `--hue` in 25: hoeveel regels paste je aan, en wat zegt dat over 7.6?

Slechts één regel:--hue: 25;. Alle tien de achtergrondkleuren veranderen automatisch van blauw naar oranje. Door kleurtokens te gebruiken, kan je een volledig kleurenpalet aanpassen zonder elke achtergrondkleur afzonderlijke te wijzigen.

## 2. Leespagina

- Waarom is de kolom op 1280 px zo'n 674 px breed en niet 65 keer 16 px?

ch is gebaseerd op de breedte van het teken 0 in het gebruikte lettertype,niet op de volledige lettergrootte. daarom is 65ch niet hetzelfde als 65rem.

- Wat verandert er als je de ratio op 1.2 zet, en hoeveel regels pas je daarvoor aan?

De verschillen tussen de lettergroottes worden kleiner. De titels worden kleiner ten opzichte van de gewone tekst. Ik moet vijf typografische tokens aanpassen in :root. de basisgrootte van 1rem blijft hetzelfde.

- Hoeveel verschillende waarden voor `margin` en `padding` staan er in je bestand, en komen ze allemaal uit de schaal?

Ik gebruik vijf verschillende spacing-waarden: 0.25rem, 0.5rem, 1rem, 2rem en 4rem. Ze komen allemaal uit de spacing-schaal. Daarnaast gebruik ik auto om het artikel te centreren

## 3. Frituur 't Pleintje

- Hoeveel declaraties staan er in je donkere query? Als het er meer dan vijf zijn: welke kleur ontsnapte?

Er staan vijf declaraties in mijn donkere media query. alleen de vijf kleurtokens worden opnieuw gedefinieerd. Alle andere stijleigenschappen blijven hetzelfde

- Het label "nieuw": wat zijn de ratio's in het licht en in het donker, en welke is de krapste?

In light mode bedraagt de contrastverhouding ongeveer 4,62:1 e in dark mode 8,56:1. light mode heeft de krapste contrastverhouding. beide voldoen aan de minimale contrastverhouding van 4,51;1

- Waarom staat de tekst van het label in `--color-surface` en niet in `white`?

Omdat --color-surface automatisch verandert wanneer het kleurenschema verandert. In light mode krijgt het label een lichte tekstkleur en in dark mode een dokere tekstkleur. Hierdppr blijft het contrast voldoende zonder extra CSS-declaraties

## 4. De kaaien

- Waarom staat de foto als achtergrond en niet als `img`?

Omdat de foto decoratief is en geen noodzakelijke informatie bevat. Met background-image kan de foto de volledige hero vullen en kan de tekst erboven geplaatst worden.

- Zonder de achtergrondkleur van `.paneel`: wat is de contrastratio van de titel op het lichtste deel van de foto?

Zonder de donkere achtergrondkleur daalt het contrast tussen de witte titel en de lichte foto. Hierdoor wordt de tekst moeilijker leesbaar. De donkere achtergrond zorgt voor voldoende contrast.

- Wat doet `background-repeat: no-repeat` met de voet, en `contain` in plaats van `cover` met de held?

bij no-repeat worden de golfjes slechts één keer weergegeven, waardoor ze niet meer de volledige footer vullen. Bij contain blijft de volledige foto zichtbaar zonder afgesneden delen, maar kan er lege ruimte ontstaan in de hero.

## 5. Fietsatelier Noord

- Staat er in `stijl.css` nog een letterlijke kleur, letter of maat buiten `:root`? Welke, en waarom ontsnapte ze?

Er staan geen letterlijke kleuren, lettertypes of letergroottes meer buiten :root. Er staan wel technische waarden zoals 1px en 2px voor randen, 1.5 en 1.1 voor regelhoogtes, 0.1em voor letterafstand en 0 voor het verwijderen van de standaard padding. Dzez waarden zijn niet afhankelijk van de huisstijl.

- Hoeveel regels telt `thema.css` zonder de `@font-face`-blokken?

10 regels: acht tokendeclaraties en twee regels voor het openen en sluiten van het :root-blok, zonder commentaar en lege regels mee te tellen.

- Wat betekent dat voor B7.1 en je eigen site?

Door met designtokens te verwerken, kan ik de volledige huisstijl van mijn eigen website aanpassen door slechts enkele waarden in :root te veranderen. Ik hoef de afzonderlijke CSS-selectors of HTML niet aan te passen. Hierdoor wordt mijn website consistenter en gemakkelijker te onderhouden.

## Thuis: B7.1 (met AI of zonder AI)

Welke route koos je? De twee screenshots van de tokenwissel staan in `site/review/`. Bij de AI-route: prompt en onbewerkte output staan in `site/review/`, en dit corrigeerde ik (met verwijzing naar de sectie of het foutnummer):

1. AI-look: (AI-kader hoofdstuk 7): ik koos bewust voor een bordeaux huisstijl me Fraunces en Atkinson Hyperlegible, passend bij mijn persoonlijke website. Ik behield mijn bestaande responsive layout.
2. Hex-strooisel zonder systeem(F7.5 en 7.6): ik controleerde of de kleuren in HSL geschreven zijn en of kleuren, lettergroottes en witruimtes via tokens worden toegepast
3.  Contrast als bijzaak (7.8): ik controleerde de contrastverhoudingen in light en dark mode.Alle twaalf berekende kleurencombinaties voldoen aan de minimale contrastverhouding van 4.5:1

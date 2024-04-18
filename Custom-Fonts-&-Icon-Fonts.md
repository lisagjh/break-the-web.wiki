**Onderzoek wat er gebeurt als custom fonts niet kunnen worden geladen en/of getoond. Of dat een icon font niet goed werkt. Werkt de site nog naar behoren?**

# Custom Fonts

## Wat als custom fonts niet werken?

Als custom fonts niet werken, word automatisch Times gebruikt, het automatische font van de meeste browsers.

<img width="150" alt="Scherm­afbeelding 2024-04-17 om 13 26 13" src="https://github.com/lisagjh/break-the-web/assets/131701505/32c6170e-ae34-4e16-9a86-b80ca18db2f6">
<img width="150" alt="Scherm­afbeelding 2024-04-17 om 13 26 59" src="https://github.com/lisagjh/break-the-web/assets/131701505/81905381-fcef-468b-8d27-2e96f8d52a6a">

Dit is een serif font, wat niet super fijn is om veel tekst te lezen op een scherm. Hiervoor kun je een fallback meegeven in css, vaak word hier arial, helvetica, sans-serif gebruikt. Dit is ook een font die automatisch in browsers zit ingebouwd, en kan dus altijd geladen worden.

## Werkt de site verder nog?

Ja. Het kan wel voor problemen zorgen wanneer de tekst in bijvoorbeeld de header specifiek gestyled is, waardoor bij het fallback of Times font de styling er niet goed uit zet, of bijvoorbeeld niet volledig in beeld is.

## Hoe kan je dit testen?

Je kan de link naar het stylesheet of document van het font verwijderen/aanpassen zodat het niet meer klopt, en zelf hier de impact van zien. Ik heb hier geen online tools voor kunnen vinden.

# Icon Fonts

## Wat als icon fonts niet werken?

Icon fonts worden door browsers gezien als tekst. Dit word opeghaald met een HTTP request, en wanneer dit niet lukt of erg traag gaat, resulteert dit in FOUC, flash of unstyled content. Hierdoor kunnen de icons geladen worden als een simpel vierkant, of soms als andere soorten tekens of symbolen. Het kan ook dat geladen word als een leeg vlak. Dit is verwarrend voor de gebruiker.


Ook worden Icon Fonts over het algemeen als tekst gezien door browsers, waardoor het niet direct accessible is. Zo kan het zijn dat screen readers het icoon overslaan, of unpronouncable zeggen. 

Een beter alternatief zijn SVG icons, omdat svgs semantisch gezien wel afbeeldingen zijn.


## Werkt de site verder nog?

Ik heb voor de icon fonts een[ project van semester 1 ](https://lisagjh.github.io/the-client-website/)gebruikt waar ik veel icon fonts heb gebruikt, en dit goed kon onderzoeken.

Ja maar nee. De site heeft nog zijn functionaliteit. maar het kan dingen erg onduidelijk maken. Zo is er op bovenstaande site een pijltje te zien wat aanduid dat de navigatie uit en in te klappen is. zonder die pijl, is dit niet te zien, en kan dit zorgen voor verwarring. 

## Hoe kan je dit testen?

Je kan de link naar het stylesheet of document van het font verwijderen/aanpassen zodat het niet meer klopt, en zelf hier de impact van zien. Ik heb hier geen online tools voor kunnen vinden.


### Bronnen

* [van alles over icon fonts en alternatieven](https://www.irigoyen.dev/blog/2021/02/17/stop-using-icon-fonts/#flash-of-unstyled-content-(fouc))



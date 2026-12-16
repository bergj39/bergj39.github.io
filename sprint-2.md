# Dark Tech Studio · Sprint 2

# Waar heb ik deze sprint aan gewerkt?

Deze sprint ben ik begonnen met het daadwerkelijk bouwen van mijn individuele onderdeel van het Dark Tech-project: de AI-teddybeer. Ik ben opnieuw vanaf nul begonnen met het prototype, omdat ik een duidelijkere richting wilde voor de manier waarop de gebruiker met de teddybeer communiceert.

Het idee is dat een kind een gesprek kan voeren met een teddybeer die zich voordoet als een AI-vriend. De fysieke teddybeer staat naast een laptop. Het gesprek vindt volledig plaats via de laptop, in een chatinterface. Hierdoor lijkt het alsof het kind met de teddybeer praat, terwijl de communicatie technisch via de laptop verloopt.

In het prototype heb ik verschillende gespreksmomenten verwerkt. Het gesprek begint met kennismaken, waarna de teddybeer vragen stelt over bijvoorbeeld interesses en gevoelens. Naarmate het gesprek vordert, worden de vragen persoonlijker en krijgt het gesprek een steeds donkerdere kant.

Ik heb bewust drie Dark Tech-thema's verwerkt:

- **Kwetsbaarheid:** de teddybeer probeert een vertrouwensband met het kind op te bouwen en vraagt naar persoonlijke gevoelens en situaties.
- **Surveillance:** de teddybeer laat merken dat hij informatie over het kind onthoudt en gebruikt.
- **Verslaving:** de teddybeer probeert het kind aan het gesprek te binden en kan reageren alsof hij het niet prettig vindt wanneer het kind weggaat.

Het doel hiervan is om te laten zien hoe een technologie die in eerste instantie onschuldig en vriendelijk lijkt, langzaam een andere kant kan laten zien.

# Mijn ontwikkelproces

## Het concept en design van de teddybeer

Een belangrijk onderdeel van mijn prototype is de fysieke teddybeer. Ik heb gekozen voor een teddybeer omdat dit een herkenbaar en vertrouwd object is voor kinderen. Hierdoor ontstaat er een contrast tussen het vriendelijke uiterlijk van de knuffel en het gedrag van de AI.

De teddybeer staat naast de laptop. Hierdoor wordt de indruk gewekt dat de knuffel zelf met het kind communiceert. Juist dat contrast vind ik interessant: een object dat normaal gesproken veiligheid en vertrouwen uitstraalt, kan ook een ongemakkelijke rol krijgen.

## Het ontwikkelen van de chatinterface

Ik heb ervoor gekozen om het gesprek via een laptop te laten verlopen. De interface heb ik bewust simpel gehouden. De gebruiker ziet voornamelijk de chat en kan via deze omgeving reageren op Teddy.

Ik wilde voorkomen dat er allerlei andere functies op het scherm staan die afleiden van het gesprek. De aandacht moet vooral liggen op de interactie tussen de gebruiker en de teddybeer.

Hieronder staan enkele afbeeldingen van mijn prototype tijdens de ontwikkeling.

<img src="images/AI%20teddy.png" alt="AI Teddy 1" width="350" style="max-width: 100%; height: auto;" />

*Figuur 1: Eerste beeld van mijn AI-teddybeer.*

<img src="images/AI%20teddy%202.png" alt="AI Teddy 2" width="350" style="max-width: 100%; height: auto;" />

*Figuur 2: Verdere ontwikkeling van het prototype.*

<img src="images/AI%20teddy%203.png" alt="AI Teddy 3" width="350" style="max-width: 100%; height: auto;" />

*Figuur 3: Een volgende versie van het prototype.*

<img src="https://github.com/user-attachments/assets/46e79ca3-c86e-41ac-8d73-e20af2842a74" alt="Code snippet" width="500" style="max-width: 100%; height: auto;" />

*Figuur 4: Code snippet.*

<img src="https://github.com/user-attachments/assets/4a4cd8c6-0513-4bbe-8d55-c5f4adc5b675" alt="Code snippet" width="500" style="max-width: 100%; height: auto;" />

*Figuur 5: Code snippet.*

<img src="https://github.com/user-attachments/assets/a64db649-4fff-41d9-b1eb-2ea45e18f98b" alt="Code snippet" width="500" style="max-width: 100%; height: auto;" />

*Figuur 6: Code snippet.*

## De ontwikkeling van de AI en het gesprek

Ik heb ervoor gekozen om nog geen echte AI of LLM te gebruiken. In plaats daarvan heb ik een gesimuleerde AI gemaakt met vooraf geschreven reacties en verschillende gespreksmomenten. Hierdoor kan ik zelf bepalen hoe de teddybeer reageert en hoe het gesprek zich ontwikkelt. Ook hoef ik hiervoor geen API of API-key te gebruiken.

Een belangrijke keuze was om het gesprek op te bouwen uit verschillende fases. Het begint met een vriendelijke kennismaking en gaat daarna steeds meer richting persoonlijke onderwerpen. Ik wil dat de gebruiker eerst vertrouwen krijgt in Teddy, voordat de donkere kant zichtbaar wordt.

Wat goed werkte, was het opdelen van het gesprek in verschillende momenten. Hierdoor kon ik beter bepalen wanneer de teddybeer bepaalde informatie vraagt en wanneer hij deze informatie later opnieuw gebruikt.

Een uitdaging was om het gesprek natuurlijk te laten aanvoelen. Omdat ik geen echte AI gebruik, moet ik zelf bepalen welke reacties bij welke antwoorden passen. Hierdoor bestaat het risico dat Teddy soms minder natuurlijk reageert dan een echte gesprekspartner.

Ook vond ik het lastig om de overgang tussen de vriendelijke en donkere kant goed op te bouwen. De verandering mag niet te snel gebeuren, omdat het juist interessant is wanneer de gebruiker eerst vertrouwen krijgt in de teddybeer.

## De technische ontwikkeling

Tijdens het programmeren wilde ik voorkomen dat het gesprek één lange reeks vaste berichten zou worden. Ik wilde dat de antwoorden van de gebruiker invloed hebben op wat de teddybeer later zegt.

Daarom heb ik gewerkt met verschillende JavaScript-bestanden. In `Choices.js` staan de verschillende gespreksmomenten en mogelijke reacties. In `Chat.js` wordt onder andere bijgehouden welke informatie de gebruiker tijdens het gesprek heeft gegeven, zoals de naam, interesses en gevoelens.

Door het prototype op te splitsen in kleinere onderdelen blijft de gespreksstructuur overzichtelijker. Ook kan ik informatie over de gebruiker tijdens het gesprek opnieuw gebruiken. Hierdoor kan Teddy bijvoorbeeld terugkomen op iets wat eerder is verteld.

Een ander technisch onderdeel dat ik verder wil ontwikkelen, is het opslaan van alle gemaakte keuzes en antwoorden. Op dit moment wil ik ervoor zorgen dat deze informatie niet verloren gaat wanneer de pagina wordt vernieuwd. Dit is belangrijk omdat ik achteraf wil kunnen terugzien welke keuzes gebruikers hebben gemaakt.

# Waar loop ik nog tegenaan?

Hoewel de basis van het prototype steeds duidelijker wordt, zijn er nog een aantal dingen die ik verder wil ontwikkelen.

Ten eerste wil ik ervoor zorgen dat alle keuzes en antwoorden van gebruikers worden opgeslagen. Ik wil de gegevens later kunnen terugzien om het testgedrag te analyseren.

Daarnaast wil ik onderzoeken of het gesprek voldoende natuurlijk overkomt. Omdat Teddy geen echte AI gebruikt, ben ik benieuwd of gebruikers alsnog het gevoel krijgen dat ze met een AI-vriend praten.

Ook twijfel ik nog over hoe duidelijk de overgang naar de donkere kant moet zijn. Ik wil dat de gebruiker eerst vertrouwen krijgt in de teddybeer, maar uiteindelijk wel merkt dat er iets niet helemaal klopt.

# Volgende sprint

In de volgende sprint wil ik mij richten op het verder ontwikkelen van de chat en het opslaan van gebruikerskeuzes. Daarnaast wil ik het prototype testen met andere gebruikers om te kijken hoe zij op de teddybeer reageren.

Ook wil ik nieuw beeldmateriaal verzamelen van het prototype. Hierbij wil ik onder andere screenshots van de chat, de verschillende gespreksmomenten en foto's van de fysieke teddybeer gebruiken. Zo kan ik op mijn portfolio niet alleen het eindresultaat laten zien, maar ook mijn ontwikkeling als maker.

Mijn doel voor de volgende sprint is om van de huidige basis een prototype te maken waarmee ik daadwerkelijk kan onderzoeken hoe kinderen en andere gebruikers reageren op een AI-teddy die steeds persoonlijker en manipulatiever wordt.

# Mijn rol en vaardigheden

**Mijn rol binnen het project:**

Ik ben verantwoordelijk voor het ontwikkelen van mijn individuele onderdeel van het prototype. Deze sprint lag mijn focus vooral op het bedenken en programmeren van het verhaal en de verschillende gespreksmomenten met JavaScript.

**Skills die ik met dit project laat zien:**

- JavaScript en programmeren
- Interactief prototypen
- Storytelling en conceptontwikkeling
- Kritisch ontwerpen
- Het verwerken van Dark Tech-thema's in een digitaal prototype

[← Home](README.md) | [Sprint 1](sprint-1.md) | [Sprint 2](sprint-2.md) | [Sprint 3](sprint-3.md) | [Sprint 4](sprint-4.md)


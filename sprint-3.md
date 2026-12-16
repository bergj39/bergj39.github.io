
# Dark Tech Studio · Sprint 3

## Waar heb ik deze sprint aan gewerkt?

Deze sprint heb ik vooral gewerkt aan twee onderdelen: het adviesrapport en het ouderdashboard. In de eerdere sprint lag mijn focus vooral op de AI-teddybeer en de manier waarop een kind met Teddy kan praten. In Sprint 3 ben ik meer gaan kijken naar de andere kant van het prototype: wat gebeurt er met de informatie die Teddy tijdens gesprekken verzamelt, en wat kunnen ouders daarvan te zien krijgen?

Het dashboard sluit aan op het idee dat ouders inzicht krijgen in het gedrag en de emoties van hun kind tijdens het gebruik van de AI-teddybeer. Ik heb hiervoor een dashboard gemaakt met verschillende onderdelen, zoals een overzicht van emoties, huilmomenten, positieve interacties, contact met Teddy of andere mensen en de ondersteuning die de AI heeft gegeven.

Daarnaast heb ik gewerkt aan het adviesrapport. Daarin hebben we de risico's van AI-companions voor jonge kinderen verder uitgewerkt. Vooral kwetsbaarheid, privacy en autonomie kwamen hierin terug. Ik vond het interessant om de ideeën uit ons prototype niet alleen te laten zien, maar ook te onderzoeken wat ze in de praktijk kunnen betekenen.

## Het ouderdashboard ontwerpen

Ik ben begonnen met het bepalen welke informatie op het dashboard zichtbaar moest worden. Ik wilde dat een ouder in één oogopslag een beeld kon krijgen van hoe het kind de afgelopen week met Teddy is omgegaan. Daarom heb ik gekozen voor meerdere kleine informatiekaarten in plaats van één lange lijst met gegevens.

Het dashboard bevat onder andere een overzicht van emoties, hoe vaak het kind heeft gehuild, positieve interacties en de verhouding tussen contact met Teddy en contact met andere mensen. Ook is er een onderdeel dat laat zien of de AI een probleem zelf heeft proberen op te lossen of het kind naar een ouder heeft doorverwezen.

De gegevens in deze versie zijn voorbeeldgegevens. Ik heb dus nog geen echte gegevens uit gesprekken met kinderen gekoppeld. Dit was vooral bedoeld om de vormgeving en de werking van het dashboard te kunnen ontwikkelen en demonstreren.

Een belangrijk onderdeel van het ontwerp is dat het dashboard niet alleen informatie laat zien, maar ook aansluit op de dark-techgedachte van ons project. Ouders krijgen namelijk inzicht in persoonlijke informatie over hun kind. Dat roept meteen een vraag op: hoeveel inzicht moeten ouders eigenlijk hebben, en hoeveel privacy houdt het kind zelf nog over?

## De technische opbouw van het dashboard

Ik heb het dashboard opgebouwd met HTML, CSS en JavaScript in één bestand. Met HTML heb ik de structuur gemaakt, met CSS de vormgeving en met JavaScript de kaarten en interacties. Ik heb ervoor gekozen om de gegevens apart in een object te zetten. Daardoor kan ik de inhoud aanpassen zonder dat ik iedere kaart helemaal opnieuw hoef op te bouwen.

Een vereenvoudigd voorbeeld van de gegevensstructuur:

```js
const DASHBOARD_DATA = {
  cards: [
    {
      id: "emotions",
      type: "donut",
      title: "Weekly emotions",
      subtitle: "Example data · past 7 days",
      center: "Past week",
      items: [
        { name: "Happy", pct: 40 },
        { name: "Calm", pct: 25 },
        { name: "Sad", pct: 15 },
        { name: "Anxious", pct: 12 },
        { name: "Angry", pct: 8 }
      ]
    }
  ]
};
```

Door deze structuur kan ik verschillende soorten kaarten gebruiken. In de code wordt gekeken naar het type kaart. Op basis daarvan wordt de juiste grafiek opgebouwd:

```js
function cardBody(card) {
  if (card.type === 'donut') return donut(card);
  if (card.type === 'bars') return bars(card);
  if (card.type === 'split') return split(card);
  if (card.type === 'hbars') return hbars(card);

  return (card.headline
    ? '<p class="headline">' + esc(card.headline) + '</p>'
    : '') + rowsHtml(card.rows);
}
```

Hierdoor hoef ik niet voor iedere kaart een compleet aparte opbouw te maken. De functie kijkt naar het type en gebruikt de bijbehorende functie om de inhoud weer te geven. Dat maakt het dashboard overzichtelijker en makkelijker aan te passen.

## De privacytimer en het verbergen van informatie

Een van de onderdelen waar ik deze sprint aan heb gewerkt, is de timer. Na een bepaalde tijd wordt de informatie op het dashboard verborgen. Het idee hierachter is dat ouders niet onbeperkt toegang houden tot de informatie. Ze moeten actief blijven kijken en op tijd meer informatie openen.
Het Dark Tech-element zit in het feit dat de informatie over het kind na een bepaalde tijd automatisch verdwijnt. Hierdoor kan een ouder niet onbeperkt blijven meekijken en moet diegene bewust omgaan met de beschikbare informatie. Dit zorgt voor een spanningsveld tussen privacy en ouderlijk toezicht: hoeveel informatie heeft een ouder nodig om het kind te kunnen helpen, en wanneer wordt meekijken juist te veel? Het privacyscherm maakt dit zichtbaar door het dashboard na de ingestelde tijd te vergrendelen.

De standaardtijd is drie minuten. Voor het testen kan ik de tijd via de URL korter maken. Bijvoorbeeld met `?timeout=10`, zodat het scherm na tien seconden wordt verborgen. De tijd wordt in de code omgezet naar milliseconden:

```js
const params = new URLSearchParams(location.search);
const HIDE_AFTER_MS = (Number(params.get('timeout')) || 180) * 1000;
```

Vervolgens controleert een functie iedere seconde of de tijd voorbij is:

```js
function tick() {
  if (isHidden) return;

  if (Date.now() >= deadline) {
    hideInfo();
    return;
  }

  showCountdown();
}

setInterval(tick, 1000);
```

Wanneer de tijd voorbij is, wordt de detailweergave gesloten, worden de kaarten leeggemaakt en verschijnt het vergrendelde scherm:

```js
function hideInfo() {
  isHidden = true;
  closeDetail();
  renderBlank();
  $('locked').classList.add('show');
  $('timer').textContent = 'Information hidden';
}
```

Ik vond dit een interessant onderdeel om te maken, omdat het een technische functie is die ook een duidelijke rol heeft binnen het concept. Het dashboard geeft ouders eerst veel inzicht, maar haalt die informatie daarna weer weg. Hierdoor ontstaat er een ongemakkelijke situatie: ouders kunnen informatie over hun kind bekijken, maar moeten er wel op tijd bij zijn.

Het is belangrijk om hierbij te benoemen dat het verbergen van de informatie niet hetzelfde is als het verwijderen van gegevens. De timer zorgt ervoor dat de informatie op het scherm niet meer zichtbaar is. Het is dus vooral een onderdeel van het provocatieve ontwerp en geen volledige privacybeveiliging.

## Vormgeving en thema's

Naast de inhoud heb ik ook gewerkt aan de vormgeving. Ik heb verschillende kleurthema's toegevoegd, zodat het dashboard een andere uitstraling kan krijgen. De thema's worden met CSS-variabelen aangepast. Een klein voorbeeld van het paarse thema:

```css
:root[data-theme="violet"] {
  --bg: #05020a;
  --ink: #f1f1f4;
  --card: #753cf0;
  --row: #8156f2;
  --bar: #d4c6f8;
}
```

Met JavaScript wordt het gekozen thema ingesteld. De keuze kan ook worden opgeslagen, zodat het thema behouden blijft wanneer de pagina opnieuw wordt geopend:

```js
function setTheme(name, save) {
  document.documentElement.dataset.theme = name;

  document.querySelectorAll('.swatch').forEach(b =>
    b.setAttribute('aria-pressed', String(b.dataset.t === name))
  );

  if (save) {
    try {
      localStorage.setItem('theme', name);
    } catch (e) {}
  }
}
```

Ik heb geleerd dat CSS-variabelen handig zijn wanneer meerdere onderdelen van een pagina dezelfde kleuren gebruiken. In plaats van overal losse kleurcodes te veranderen, kan ik de variabelen aanpassen en verandert het thema op meerdere plekken tegelijk.

<img src="images/Dashboard" alt="Dashboard proto" width="350" style="max-width: 100%; height: auto;" />

## Waar liep ik tegenaan?

Een uitdaging was om de verschillende soorten informatie op een duidelijke manier te presenteren. Niet iedere waarde past goed in dezelfde grafiek. Daarom heb ik verschillende kaarttypen gebruikt, zoals een donutgrafiek, staafgrafieken en horizontale balken. Ik moest daarbij goed opletten dat het dashboard niet te druk werd en dat de informatie nog steeds snel te begrijpen was.

Ook de timer vroeg om extra aandacht. Ik moest niet alleen een aftellende tijd tonen, maar er ook voor zorgen dat de informatie daadwerkelijk uit beeld verdween wanneer de tijd voorbij was. Daarbij moest het detailvenster ook gesloten worden. Anders zou een deel van de informatie nog zichtbaar kunnen blijven.

Een ander punt is dat de gegevens op dit moment nog voorbeeldgegevens zijn. De kaarten worden dus nog niet gevuld met echte informatie uit de AI-teddybeer. Ik heb deze sprint vooral de interface en de werking van het dashboard opgebouwd. Een koppeling met echte gebruiksgegevens zou een volgende technische stap zijn.

## Het adviesrapport

Naast het dashboard heb ik deze sprint gewerkt aan het eerste concept van het adviesrapport. Hierin hebben we de risico's van AI-companions voor jonge kinderen verder onderzocht en beschreven. De leeftijdsgroep van ons prototype maakt dit onderwerp extra belangrijk, omdat kinderen nog bezig zijn met hun sociale en emotionele ontwikkeling.

In het rapport heb ik onder andere gekeken naar privacy, autonomie en transparantie. Het dashboard maakt bijvoorbeeld zichtbaar hoeveel informatie een ouder over het kind kan krijgen. Dat kan behulpzaam lijken, maar het kan ook betekenen dat het kind minder ruimte heeft voor privacy. Ook kan het kind steeds meer op Teddy gaan vertrouwen wanneer de AI kleine problemen overneemt of altijd direct beschikbaar is.

Een belangrijk inzicht uit het rapport is dat AI een hulpmiddel kan zijn, maar geen vervanging moet worden voor aandacht en contact met ouders of andere mensen. Daarom is het belangrijk om afhankelijkheid te voorkomen, zo min mogelijk persoonlijke gegevens te verzamelen en duidelijk te maken dat de AI geen echt persoon is.

## Werken met de hardware en het solderen

Naast het programmeren van het dashboard heb ik deze sprint ook gewerkt aan de fysieke kant van ons prototype. Hierbij ben ik bezig geweest met het solderen van onderdelen voor de teddybeer. Dit was voor mij een nieuwe ervaring, omdat ik normaal gesproken vooral bezig ben met software en programmeren.

Door hiermee aan de slag te gaan, heb ik geleerd hoe ik onderdelen met elkaar kan verbinden door te solderen. Ik vond dit interessant, omdat ik hierdoor beter begreep wat er allemaal nodig is om een digitaal prototype ook daadwerkelijk fysiek te laten werken.

Het was even wennen, omdat ik niet alleen achter mijn laptop bezig was, maar ook praktisch met de hardware moest werken. Ik heb hierdoor iets nieuws geleerd wat ik normaal niet zo snel zou tegenkomen tijdens het programmeren.

<p align="center">
  <img src="images/Sold1.jpeg" width="250">
  <img src="images/Sold2.jpeg" width="250">
  <img src="images/sold3.jpeg" width="250">
</p>

## Wat heb ik deze sprint geleerd?

Deze sprint heb ik vooral geleerd hoe ik een dashboard kan opbouwen met verschillende soorten gegevens en herbruikbare functies. Ik heb meer gewerkt met JavaScript om informatie op basis van een datastructuur weer te geven. Ook heb ik geoefend met timers, het aanpassen van CSS-thema's en het opslaan van een instelling in de browser.

Daarnaast heb ik geleerd dat een technische keuze invloed kan hebben op de ervaring van de gebruiker. De privacytimer is daar een voorbeeld van. Technisch gezien is het een timer die informatie verbergt, maar binnen ons concept zorgt dit ervoor dat ouders druk kunnen voelen om op tijd informatie te bekijken. Daardoor heeft de functie ook een ethische betekenis.

Ik merkte ook dat het belangrijk is om tijdens het bouwen terug te blijven kijken naar de onderzoeksvraag. Een dashboard kan er technisch goed uitzien, maar dat betekent niet automatisch dat het ook een goede oplossing is voor de privacy en autonomie van een kind.

## Mijn rol en volgende stappen

Mijn werkzaamheden deze sprint lagen vooral bij het ontwikkelen van het ouderdashboard en het uitwerken van het adviesrapport. Ik heb de structuur van het dashboard gemaakt, de verschillende informatiekaarten opgebouwd en gewerkt aan de timer en de kleurthema's. Daarnaast heb ik bijgedragen aan het verder uitwerken van de risico's en aanbevelingen in het adviesrapport.

Voor een volgende versie zou ik willen onderzoeken hoe het dashboard met echte gegevens uit de AI-teddybeer kan werken. Ook zou ik het dashboard willen testen met gebruikers om te kijken of de informatie duidelijk is en hoe zij reageren op het automatisch verbergen van gegevens. Daarbij wil ik vooral onderzoeken of de timer het gewenste ongemakkelijke gevoel oproept en of gebruikers begrijpen wat dit betekent voor privacy.

Als ik terugkijk op Sprint 3, heb ik een stap gezet van alleen de interactie met de teddybeer naar het bredere systeem eromheen. Ik heb niet alleen gekeken naar wat het kind ziet, maar ook naar wat ouders te zien krijgen en welke gevolgen dat kan hebben. Dat heeft mij geholpen om het prototype meer als één geheel te bekijken en de technische keuzes beter te verbinden aan het dark-techonderwerp.

## Vaardigheden die ik deze sprint heb gebruikt

- HTML, CSS en JavaScript
- Data structureren en dynamisch weergeven
- Interactieve dashboards bouwen
- Timers en browseropslag gebruiken
- Interfaceontwerp en visualisatie
- Ethisch en kritisch ontwerpen
- Onderzoeksresultaten verwerken in een adviesrapport

[← Home](README.md) | [Sprint 1](sprint-1.md) | [Sprint 2](sprint-2.md) | [Sprint 3](sprint-3.md) | [Sprint 4](sprint-4.md)

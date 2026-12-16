# My first language model - DevLog

---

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


# Sprint 4

## Waar heb ik aan gewerkt
Tijdens deze sprint heb ik verder gewerkt aan het ouderdashboard. Ik wilde hier een nieuwe functionaliteit aan toevoegen waarmee ouders een persoonlijkheidsrichting voor hun kind kunnen kiezen. Teddy krijgt op basis van deze keuze verschillende prompts die erop gericht zijn om bepaalde eigenschappen bij het kind aan te moedigen.

Het idee hierachter is dat de ouder niet alleen kan zien hoe het kind met Teddy omgaat, maar ook invloed kan uitoefenen op de manier waarop Teddy met het kind communiceert en welk gedrag Teddy probeert te stimuleren.

Dit sluit aan bij het dark-techconcept. De AI lijkt op het eerste gezicht een behulpzame knuffel, maar kan ondertussen bewust invloed uitoefenen op de ontwikkeling van een jong kind.

## Mijn rol binnen het project

Tijdens deze sprint heb ik mij vooral beziggehouden met de verdere ontwikkeling van het ouderdashboard en de nieuwe personality-functionaliteit.

Mijn werkzaamheden waren:

- Onderzoek doen naar verschillende persoonlijkheidsmodellen.
- DISC vergelijken met MBTI en Big Five.
- Een personality-keuzepagina ontwerpen en programmeren.
- De geselecteerde personality opslaan en opnieuw inladen.
- Een Flask-server opzetten om de HTML-pagina's via Python te laten werken.
- Onderzoeken hoe het dashboard uiteindelijk met Teddy en de Python-functionaliteit kan communiceren.
- De nieuwe functionaliteit testen.
- Drie posters maken voor FLOOR.
- Verder werken aan het adviesrapport.

## Experimenten en prototyping

### Onderzoek naar persoonlijkheidsmodellen

Voordat ik de personality-keuze kon programmeren, moest ik eerst bepalen welk persoonlijkheidsmodel ik wilde gebruiken. Ik wilde niet zomaar vier verschillende persoonlijkheden verzinnen, maar een bestaand model als uitgangspunt nemen.

Ik heb drie modellen met elkaar vergeleken: DISC, MBTI en Big Five. Ik heb hierbij gekeken naar vijf onderdelen: begrijpelijkheid voor ouders, het aantal keuzes, hoe makkelijk de eigenschappen naar prompts te vertalen zijn, de technische haalbaarheid en de hoeveelheid verschillende eigenschappen.

| Onderdeel | DISC | MBTI | Big Five |
|---|---:|---:|---:|
| Begrijpelijk voor ouders | 5 | 3 | 3 |
| Aantal keuzes overzichtelijk | 5 | 2 | 3 |
| Vertalen naar prompts | 5 | 3 | 4 |
| Technisch haalbaar | 5 | 3 | 3 |
| Verschillende eigenschappen | 3 | 5 | 5 |
| **Totaal** | **23/25** | **16/25** | **18/25** |

De cijfers zijn mijn eigen beoordeling op basis van de eisen van het prototype. Het zijn geen wetenschappelijke scores of resultaten uit een gebruikerstest.

Uiteindelijk heb ik gekozen voor DISC. Dit model bestaat uit vier duidelijke persoonlijkheidsrichtingen:

- **D – Dominance:** zelfstandigheid, initiatief nemen en besluitvaardigheid.
- **I – Influence:** enthousiasme, sociale interactie en jezelf uiten.
- **S – Steadiness:** geduld, rust en behulpzaamheid.
- **C – Conscientiousness:** zorgvuldigheid, nadenken en structuur.

Ik heb voor DISC gekozen omdat de vier richtingen relatief eenvoudig uit te leggen zijn aan ouders. Daarnaast kan ik iedere richting koppelen aan een eigen set prompts. Hierdoor blijft de functionaliteit overzichtelijk en is deze technisch haalbaar binnen mijn prototype.

MBTI heb ik niet gekozen omdat dit model zestien verschillende persoonlijkheidstypen heeft. Dit zou betekenen dat ik veel meer keuzes en promptsets moet ontwikkelen. Dat maakt de interface ingewikkelder en is voor de huidige omvang van het prototype niet nodig.

Big Five heb ik ook onderzocht. Dit model bestaat uit vijf persoonlijkheidsdimensies en biedt meer nuance. Ik vond dit interessant, maar het zou ingewikkelder zijn om ouders deze dimensies te laten instellen en om ze om te zetten naar concrete prompts.

DISC is dus vooral gekozen vanwege de praktische toepasbaarheid. Ik gebruik het als inspiratie voor vier gedragsrichtingen en niet als een wetenschappelijk gevalideerde manier om de persoonlijkheid van jonge kinderen vast te stellen.

Meer informatie over de vergelijking staat in mijn aparte onderzoek:

[**Bekijk het vergelijkende onderzoek naar persoonlijkheidsmodellen →**](onderzoek-persoonlijkheidsmodellen.md)

### De personality-keuzepagina ontwikkelen

Na het onderzoek heb ik de personality-keuzepagina gemaakt. Op deze pagina kan een ouder kiezen welke persoonlijkheidsrichting Teddy bij het kind moet stimuleren.

Ik heb gekozen voor vier afzonderlijke kaarten in plaats van een dropdownmenu. Hierdoor kan de ouder de verschillende richtingen direct bekijken en vergelijken. Iedere kaart bevat een naam en een korte uitleg over de eigenschappen die bij de gekozen richting horen.

<img src="images/DashboardPer.png" width="450">

Ik heb de pagina zo ontworpen dat de geselecteerde kaart duidelijk herkenbaar is. Dit voorkomt dat de ouder niet weet welke optie is geselecteerd. Ook heb ik een aparte save-knop toegevoegd, zodat de ouder bewust de keuze bevestigt.

Een belangrijke toevoeging is de uitleg op de pagina:

```html
<p>
    Choose the personality style you want Teddy to encourage.
    Teddy will adapt the way he communicates with your child
    based on this selection.
</p>
```

Deze tekst legt uit dat de ouder een persoonlijkheidsrichting kiest die Teddy moet stimuleren.

De functionaliteit gaat dus verder dan alleen het aanpassen van de communicatiestijl. De bedoeling is dat Teddy prompts ontvangt die het kind in de richting van de gekozen eigenschappen proberen te sturen.

Ik heb ook een disclaimer toegevoegd:

```html
<p>
    This selection influences how Teddy communicates.
    It does not determine or define your child's personality.
</p>
```

Deze disclaimer maakt duidelijk dat de gekozen optie niet bepaalt wie het kind daadwerkelijk is. Toch zit hier een interessante tegenstelling in het ontwerp. Hoewel de keuze de persoonlijkheid van het kind niet letterlijk vastlegt, probeert Teddy wel bewust bepaalde eigenschappen aan te moedigen.

Dit is precies het soort ethische spanning dat ik met het prototype wil onderzoeken.

### De personality-keuze opslaan

Een belangrijk onderdeel van de implementatie was ervoor zorgen dat de gekozen personality bewaard blijft. Ik wilde voorkomen dat de ouder na iedere keer opnieuw openen van de pagina een keuze moet maken.

Hiervoor heb ik `localStorage` gebruikt. Dit is een functie van de browser waarmee gegevens lokaal opgeslagen kunnen worden.

De functie om een eerder opgeslagen keuze op te halen ziet er als volgt uit:

```javascript
function loadPersonality() {
    selectedPersonality = localStorage.getItem("childPersonality");
    updateSelection();
}
```

Hier haal ik de opgeslagen waarde op onder de naam `childPersonality`. Daarna wordt `updateSelection()` uitgevoerd om de juiste kaart op de pagina als geselecteerd weer te geven.

Voor het opslaan gebruik ik de volgende code:

```javascript
saveButton.addEventListener("click", () => {
    if (!selectedPersonality) return;

    localStorage.setItem(
        "childPersonality",
        selectedPersonality
    );

    status.textContent = "Personality successfully saved.";
});
```

Eerst controleert de code of er daadwerkelijk een personality geselecteerd is. Als dit niet zo is, wordt het opslaan overgeslagen.

Daarna wordt de gekozen waarde opgeslagen. Ook krijgt de ouder een bevestigingsmelding te zien.

Ik heb voor `localStorage` gekozen omdat het prototype geen database nodig heeft om deze instelling te bewaren. Het is een eenvoudige oplossing die goed werkt voor het testen van de interface.

Een nadeel is dat de gegevens alleen lokaal in de browser worden opgeslagen. Hierdoor is de keuze niet automatisch beschikbaar op een ander apparaat. Voor een uiteindelijke versie zou ik moeten onderzoeken hoe deze gegevens via de Python-backend opgeslagen en beschikbaar gemaakt kunnen worden.

### De personality vertalen naar prompts

Het doel van de personality-keuze is dat Teddy op basis van de keuze van de ouder een bepaalde set prompts gebruikt.

Een vereenvoudigd voorbeeld van hoe ik deze richtingen aan prompts kan koppelen:

```javascript
const personalityPrompts = {
    D: "Encourage the child to make their own decisions and take initiative.",

    I: "Encourage the child to express themselves and interact with others.",

    S: "Encourage the child to be patient, calm and supportive.",

    C: "Encourage the child to think carefully and approach situations in a structured way."
};
```

Ik heb dit op deze manier uitgewerkt omdat iedere personality een eigen richting heeft. Wanneer een ouder bijvoorbeeld voor D kiest, moet Teddy andere gedragsrichtingen aanmoedigen dan wanneer de ouder voor S kiest.

Deze code is een vereenvoudigd voorbeeld van de promptindeling. De uiteindelijke koppeling met de daadwerkelijke AI moet ervoor zorgen dat de geselecteerde waarde ook daadwerkelijk bij de juiste prompt terechtkomt.

Dit onderdeel is belangrijk voor het dark-techconcept. De ouder bepaalt namelijk welke eigenschappen de AI probeert te stimuleren. Het kind heeft hier zelf niet bewust voor gekozen.

## Ontwerp- en technische keuzes

### Waarom ik Flask heb gebruikt

Tijdens het ontwikkelen van de personality-pagina liep ik tegen een technisch probleem aan. Ik werkte met HTML, CSS en JavaScript, maar het dashboard moet uiteindelijk ook kunnen communiceren met Teddy en de achterliggende Python-functionaliteit.

Een losse HTML-pagina is niet voldoende voor deze verdere integratie. Daarom moest ik een manier vinden om de bestaande interface via Python beschikbaar te maken.

Ik heb hiervoor Flask gebruikt. Flask is een lichtgewicht Python-framework waarmee ik een lokale webserver kan opzetten.

Ik heb niet voor een groter framework gekozen omdat mijn prototype geen uitgebreide backend nodig heeft. Ik wilde vooral de bestaande HTML-pagina's kunnen behouden en deze via Python kunnen openen.

De Flask-server begint met:

```python
from pathlib import Path
from flask import Flask, send_from_directory

DASHBOARD_DIRECTORY = Path(__file__).resolve().parent
app = Flask(__name__)
```

Met `Path` bepaal ik de locatie van de projectbestanden. Daarna maak ik met `Flask(__name__)` de applicatie aan.

Vervolgens heb ik verschillende routes toegevoegd:

```python
@app.get("/")
def dashboard():
    return send_from_directory(
        DASHBOARD_DIRECTORY,
        "Dashboard.html"
    )


@app.get("/Personality.html")
@app.get("/personality")
def personality():
    return send_from_directory(
        DASHBOARD_DIRECTORY,
        "Personality.html"
    )
```

De eerste route opent het dashboard. De andere routes openen de personality-pagina.

Ik gebruik `send_from_directory()` omdat ik de bestaande HTML-bestanden vanuit dezelfde projectmap wil aanbieden. Hierdoor hoef ik de HTML niet in Python zelf te schrijven.

Om de server te starten gebruik ik:

```python
if __name__ == "__main__":
    app.run(
        host="127.0.0.1",
        port=5000,
        debug=False
    )
```

Hiermee start de server lokaal op poort 5000. Ik kan het dashboard openen via:

```text
http://127.0.0.1:5000
```

En de personality-pagina via:

```text
http://127.0.0.1:5000/Personality.html
```

Ik heb Flask gekozen omdat het een eenvoudige manier biedt om mijn bestaande frontend met Python te combineren. Daarnaast vormt het een basis voor de verdere communicatie tussen het dashboard en Teddy.

### De verbinding tussen het dashboard, Python en Teddy

Een belangrijk doel van het gebruik van Python is dat het dashboard uiteindelijk niet los van Teddy functioneert. De geselecteerde personality moet namelijk doorgegeven kunnen worden aan de achterliggende functionaliteit, zodat Teddy de juiste prompts kan gebruiken.

De gewenste communicatie ziet er ongeveer zo uit:

```text
Ouder kiest personality
        |
        v
Personality.html
        |
        v
JavaScript slaat keuze op
        |
        v
Python / Flask
        |
        v
Geselecteerde personality
        |
        v
Bijbehorende prompts voor Teddy
```

Ik heb Flask gebruikt om deze structuur mogelijk te maken. De huidige Flask-code zorgt ervoor dat de pagina's via Python bereikbaar zijn. De volledige communicatie waarbij de gekozen personality daadwerkelijk vanuit de interface naar de AI wordt doorgestuurd, moet afzonderlijk worden gekoppeld en getest.

Dit is een belangrijk verschil. Het openen van de pagina via Flask betekent nog niet automatisch dat Teddy de geselecteerde personality al gebruikt.

Ik heb deze technische basis alvast opgezet zodat ik de functionaliteit later verder kan uitbreiden zonder de bestaande interface opnieuw te hoeven bouwen.

## Problemen en hoe ik deze heb opgelost

Tijdens deze sprint liep ik tegen een aantal technische en ontwerpgerelateerde problemen aan.

Het grootste technische probleem was dat het dashboard uiteindelijk via Python moet werken om verbinding te kunnen maken met Teddy. Tot nu toe werkte ik voornamelijk met losse HTML-, CSS- en JavaScript-bestanden. Dit was voldoende om de interface te ontwikkelen, maar niet voldoende voor de verdere integratie met de Python-functionaliteit.

Ik moest daarom een manier vinden om de bestaande pagina's via Python te laten werken. Ik heb dit opgelost door Flask te gebruiken. Hiermee kan ik de verschillende HTML-pagina's via één lokale server openen en later uitbreiden met routes voor het uitwisselen van gegevens.

Een ander probleem was het bewaren van de gekozen personality. Ik wilde dat de keuze niet verloren ging wanneer de pagina opnieuw werd geladen. Hiervoor heb ik `localStorage` gebruikt. Dit was voor het prototype een eenvoudige oplossing, zonder dat ik direct een database hoefde te bouwen.

Ook moest ik nadenken over welk persoonlijkheidsmodel ik zou gebruiken. DISC, MBTI en Big Five hebben allemaal verschillende eigenschappen en mogelijkheden. Ik heb ze daarom met elkaar vergeleken en uiteindelijk voor DISC gekozen vanwege de overzichtelijke indeling en de mogelijkheid om de vier richtingen aan prompts te koppelen.

Een belangrijk ontwerpvraagstuk was dat de personality-keuze niet zomaar een instelling is. De ouder kiest namelijk welke eigenschappen Teddy bij het kind moet stimuleren. Hierdoor kan de AI invloed uitoefenen op het gedrag en de ontwikkeling van het kind. Ik heb dit meegenomen in het ontwerp en in de verdere uitwerking van het adviesrapport.

## Belangrijke iteraties

Tijdens deze sprint heb ik verschillende onderdelen van het prototype aangepast en uitgebreid.

**1. Onderzoek naar persoonlijkheidsmodellen**

Ik ben begonnen met het vergelijken van DISC, MBTI en Big Five. Hierdoor kon ik een onderbouwde keuze maken voor het model dat ik in het prototype wilde gebruiken.

**2. Een aparte personality-pagina**

Ik heb een aparte pagina gemaakt waarop ouders de vier DISC-richtingen kunnen bekijken en selecteren. Ik heb hiervoor kaarten gebruikt in plaats van een dropdownmenu, zodat de eigenschappen direct zichtbaar zijn.

**3. De selectie opslaan**

Ik heb `localStorage` toegevoegd zodat de gekozen personality bewaard blijft wanneer de pagina opnieuw wordt geladen.

**4. Flask toevoegen**

Ik heb een Flask-server opgezet zodat het dashboard en de personality-pagina via Python beschikbaar zijn. Dit is een belangrijke stap richting de verdere koppeling met Teddy.

**5. Personality koppelen aan prompt-richtingen**

Ik heb de vier persoonlijkheidsrichtingen vertaald naar verschillende promptdoelen. Hierdoor wordt duidelijk hoe de keuze van de ouder invloed kan hebben op de manier waarop Teddy het kind probeert te sturen.

## Test uitvoeren

Tijdens deze sprint heb ik de personality-functionaliteit getest. Hierbij wilde ik vooral controleren of de pagina goed werkt en of de gekozen personality op de juiste manier wordt opgeslagen.

Ik heb de volgende onderdelen meegenomen in de test:

| Testonderdeel | Wat ik wilde controleren |
|---|---|
| Personality-pagina openen | Of de pagina via Flask bereikbaar is. |
| DISC-kaarten selecteren | Of de ouder een van de vier richtingen kan kiezen. |
| Visuele selectie | Of duidelijk zichtbaar is welke kaart geselecteerd is. |
| Save-knop | Of de gekozen personality opgeslagen kan worden. |
| Geen selectie | Of opslaan niet mogelijk is wanneer er nog niets geselecteerd is. |
| Pagina opnieuw laden | Of de eerder gekozen personality opnieuw wordt ingeladen. |
| Flask-server | Of zowel het dashboard als de personality-pagina bereikbaar zijn. |

Een belangrijk onderdeel van de test was het opnieuw laden van de pagina. Hiermee kon ik controleren of de gekozen personality niet alleen tijdelijk geselecteerd bleef, maar ook daadwerkelijk in de browser werd opgeslagen.

Ik heb ook gekeken naar de rol van Flask. Hierbij was het belangrijk dat beide HTML-pagina's via de Python-server geopend konden worden.

De test van de interface en opslag zegt nog niet automatisch dat de AI de juiste prompts gebruikt. Daarvoor moet ook de communicatie tussen de gekozen personality, Python en Teddy worden getest.


## FLOOR

Voor FLOOR heb ik deze sprint drie verschillende posters gemaakt rondom Teddy. Iedere poster heeft een eigen doelgroep en een eigen boodschap. Ik wilde hiermee laten zien hoe hetzelfde product op verschillende manieren gepresenteerd kan worden, afhankelijk van wie je probeert te bereiken.

### 1. Poster gericht op kinderen

<img src="images/ChildPos.png" width="300">

De eerste poster is gericht op kinderen. Hierbij heb ik gekozen voor een aantrekkelijke en vriendelijke uitstraling, zodat Teddy eruitziet als een leuke knuffel waarmee kinderen kunnen spelen en praten.

Ik heb bewust gekozen voor een positieve reclame-uitstraling. Dit laat zien hoe een AI-companion aan kinderen verkocht kan worden als iets leuks en onschuldigs. De poster maakt hierdoor niet direct duidelijk welke risico's er achter het product kunnen zitten. Dit sluit aan bij het dark-techconcept, omdat de negatieve gevolgen niet altijd zichtbaar zijn voor de gebruiker.

### 2. Poster gericht op ouders

<img src="images/ParentPos.png" width="300">

De tweede poster is gericht op ouders. Bij deze poster ligt de nadruk meer op de voordelen die Teddy kan bieden. Ik wilde laten zien hoe het product aan ouders gepresenteerd kan worden als een hulpmiddel dat hun kind gezelschap houdt en inzicht kan geven in de ontwikkeling en emoties van hun kind.

Deze poster laat ook een belangrijk probleem zien binnen het project: ouders kunnen een AI-companion aantrekkelijk vinden omdat deze ondersteuning biedt wanneer zij zelf druk zijn. Hierdoor bestaat het risico dat de AI steeds meer taken overneemt die normaal bij menselijke aandacht en opvoeding horen.

### 3. Dystopische film-/documentaireposter

<img src="images/MoviePos.png" width="300">

De derde poster heeft een compleet andere insteek. Dit is een dystopische film- of documentaireposter waarin de negatieve toekomst van AI-companions centraal staat.

Met deze poster wilde ik laten zien wat er kan gebeuren wanneer kinderen steeds afhankelijker worden van AI en technologie een steeds grotere rol krijgt in hun opvoeding. De poster heeft daarom een donkerdere uitstraling dan de andere twee posters.

Het idee is om de kijker te laten nadenken over de mogelijke gevolgen van een wereld waarin AI-companions een groot deel van het sociale en emotionele contact met kinderen overnemen.

### Waarom drie verschillende posters?

Ik heb gekozen voor drie posters omdat ik hiermee drie verschillende perspectieven kan laten zien: het kind, de ouder en de mogelijke maatschappelijke gevolgen.

De kinderposter laat zien hoe aantrekkelijk het product voor kinderen kan worden gemaakt. De ouderposter laat zien hoe het product aan ouders verkocht kan worden. De dystopische poster laat vervolgens zien welke risico's achter deze positieve presentatie kunnen schuilgaan.

Samen vormen de posters een contrast tussen de commerciële belofte van Teddy en de mogelijke negatieve gevolgen van het gebruik van AI bij jonge kinderen.

## Adviesrapport

Tijdens deze sprint heb ik verder gewerkt aan mijn adviesrapport. De nieuwe personality-functionaliteit heeft invloed op de ethische onderwerpen die ik hierin bespreek.

Een belangrijk risico is paternalistisch gedrag. De ouder kiest namelijk welke eigenschappen Teddy bij het kind moet stimuleren. Vervolgens probeert de AI het kind in deze richting te sturen.

Hierdoor ontstaat een probleem rondom de autonomie van het kind. Een kind tussen de 3 en 7 jaar kan nog niet goed overzien waarom Teddy bepaalde reacties geeft of waarom de AI steeds bepaald gedrag aanmoedigt.

Daarnaast speelt kwetsbaarheid een grote rol. Jonge kinderen kunnen de reacties van Teddy als betrouwbaar of vanzelfsprekend ervaren. Wanneer Teddy steeds probeert bepaalde eigenschappen te stimuleren, kan het kind beïnvloed worden zonder dat het zich daarvan bewust is.

Ik wil daarom in het adviesrapport benadrukken dat ontwikkelaars goed moeten nadenken over de invloed van prompts. De AI moet kinderen kunnen ondersteunen zonder hun gedrag volledig te sturen of de verwachtingen van ouders op te leggen.

Ook moet voor ouders duidelijk zijn welke invloed hun gekozen personality heeft. Alleen aangeven dat de keuze de persoonlijkheid van het kind niet bepaalt, is niet voldoende wanneer Teddy wel bewust probeert bepaalde eigenschappen te stimuleren.

## Wat heb ik geleerd?

Tijdens deze sprint heb ik geleerd hoe ik een bestaande frontend kan combineren met een Python-server. Door Flask te gebruiken heb ik meer inzicht gekregen in hoe een webapplicatie opgebouwd kan worden en hoe verschillende pagina's via dezelfde server beschikbaar kunnen worden gemaakt.

Ook heb ik geleerd hoe ik met `localStorage` gegevens kan bewaren in de browser. Dit is een eenvoudige oplossing voor een prototype, maar ik begrijp nu ook beter dat deze oplossing niet automatisch geschikt is voor het opslaan van gevoelige gegevens in een echte toepassing.

Daarnaast heb ik geleerd dat een technische functionaliteit ook een grotere ethische betekenis kan hebben. De personality-keuze lijkt op het eerste gezicht een eenvoudige instelling voor ouders, maar heeft veel invloed op het concept. Teddy probeert namelijk bewust bepaalde eigenschappen bij een kind te stimuleren.

Dit heeft mij geholpen om de technische ontwikkeling beter te koppelen aan de ethische onderwerpen in mijn adviesrapport.

## Wat zou ik bij een volgende iteratie anders doen?

Tot slot zou ik meer aandacht besteden aan het testen met gebruikers. Vooral de vraag of ouders begrijpen dat ze met deze functie invloed kunnen uitoefenen op de ontwikkeling van hun kind, vind ik interessant.





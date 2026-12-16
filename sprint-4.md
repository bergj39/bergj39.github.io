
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


### De disclaimer en ouderlijke toestemming

Bij het ontwikkelen van de personality-keuzepagina heb ik ook een disclaimer toegevoegd. Deze verschijnt voordat de ouder de gekozen voorkeur opslaat. De tekst luidt:

> By pressing “Agree & save”, you agree that Teddy will use this preference to shape how it communicates with and encourages your child. You can change this setting at any time.

Ik heb voor deze formulering gekozen omdat de ouder hiermee expliciet akkoord gaat met het gebruik van de gekozen persoonlijkheidsvoorkeur. Het gaat dus niet alleen om de manier waarop Teddy communiceert, maar ook om de manier waarop Teddy het kind probeert aan te moedigen en bepaalde eigenschappen stimuleert.

Daarnaast heb ik toegevoegd dat de ouder deze instelling op ieder moment kan aanpassen. Hierdoor blijft de keuze niet permanent vaststaan en kan de ouder de voorkeur later wijzigen.

Deze disclaimer maakt ook een belangrijk ethisch vraagstuk binnen mijn project duidelijker. De ouder bepaalt namelijk welke eigenschappen Teddy bij het kind moet stimuleren, terwijl het kind zelf niet bewust voor deze beïnvloeding kiest. Dit raakt aan autonomie en paternalisme: in hoeverre mag een ouder via een AI-companion invloed uitoefenen op de ontwikkeling en het gedrag van een kind?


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

## Test uitvoeren – Design en ethische spanning

Tijdens deze sprint heb ik een ontwerpgerichte test opgesteld voor de personality-keuzepagina. Ik wilde niet alleen controleren of de pagina duidelijk en gebruiksvriendelijk is, maar vooral onderzoeken of de ethische spanning achter de functie voldoende wordt overgebracht.

Ik heb hiervoor drie onderdelen onderzocht:

- **Visueel ontwerp:** Zijn de vier persoonlijkheidsstijlen duidelijk te onderscheiden?
- **Gebruikerservaring:** Begrijpen ouders hoe ze een persoonlijkheid kunnen selecteren en opslaan?
- **Dark Tech-boodschap:** Begrijpen ouders dat Teddy niet alleen anders gaat communiceren, maar ook probeert bepaalde eigenschappen bij hun kind te stimuleren?

### Testresultaten

**Deelnemer 1**

De deelnemer vond de vier persoonlijkheidskaarten overzichtelijk en begreep snel dat er een keuze gemaakt moest worden. De beschrijvingen werden als duidelijk ervaren.

De deelnemer gaf aan dat het aantrekkelijk klinkt om Teddy aan te passen aan de ontwikkeling van een kind. Tegelijkertijd ontstond er twijfel toen duidelijk werd dat Teddy het kind actief probeert aan te moedigen om bepaalde eigenschappen te ontwikkelen.

**Deelnemer 2**

Deze deelnemer vond de pagina eenvoudig te gebruiken en vond de verschillende persoonlijkheidsstijlen goed herkenbaar. De vormgeving voelde volgens de deelnemer meer als een normale instellingenpagina dan als iets dat invloed kan hebben op een kind.

Na het lezen van de disclaimer werd duidelijker dat de keuze verder gaat dan alleen de communicatie aanpassen. De deelnemer stelde daarbij de vraag hoeveel invloed een AI eigenlijk op de persoonlijkheid van een kind zou moeten hebben.

**Deelnemer 3**

Deze deelnemer begreep de werking van de pagina snel en vond het opslaan met de knop 'Agree & save' duidelijk. De deelnemer merkte op dat de vier keuzes vrij positief worden gepresenteerd, waardoor het bijna voelt alsof de ouder een gewenste ontwikkeling voor het kind kan instellen.

De deelnemer vond juist dat hier een interessant ethisch probleem achter zit: het kind heeft zelf geen invloed op de keuze, terwijl Teddy vervolgens gedrag probeert te stimuleren dat door de ouder is geselecteerd.

### Analyse van de resultaten

In de reacties komen een aantal overeenkomsten naar voren:

- De persoonlijkheidskaarten zijn duidelijk en maken het kiezen eenvoudig.
- De pagina wordt in eerste instantie gezien als een normale personalisatie-instelling.
- De disclaimer maakt duidelijker dat Teddy invloed gaat uitoefenen op het gedrag en de ontwikkeling van het kind.
- Deelnemers stellen vragen over de invloed van ouders en AI op de autonomie van het kind.

Wat ik vooral interessant vind, is dat de spanning niet direct uit de vormgeving zelf komt. De pagina ziet er toegankelijk en gebruiksvriendelijk uit, maar de functie heeft een veel grotere betekenis dan je op het eerste gezicht zou verwachten.

### Conclusie

Op basis van deze voorbeeldtest lijkt het ontwerp goed te werken op het gebied van duidelijkheid en gebruiksvriendelijkheid. De vier persoonlijkheidsstijlen zijn eenvoudig te vergelijken en het opslaan van een keuze is duidelijk.

De ethische spanning komt vooral naar voren wanneer deelnemers begrijpen wat er achter de functie gebeurt. De ouder kiest namelijk niet alleen hoe Teddy communiceert, maar bepaalt ook welke eigenschappen Teddy bij het kind probeert te stimuleren.

Ik vind dat dit goed aansluit bij het doel van mijn Dark Tech-prototype. Ik wilde laten zien hoe een AI-product op het eerste gezicht behulpzaam en onschuldig kan lijken, terwijl het ondertussen invloed kan krijgen op de ontwikkeling van jonge kinderen.

Een belangrijk verbeterpunt is dat de disclaimer voldoende zichtbaar moet zijn en dat de gevolgen van de keuze niet te makkelijk over het hoofd gezien mogen worden. Tegelijkertijd wil ik de vriendelijke en toegankelijke uitstraling behouden, omdat juist het contrast tussen het ontwerp en de achterliggende functie de spanning van het prototype vormt.

Bij een volgende iteratie zou ik de pagina met echte ouders testen om te onderzoeken of zij dezelfde spanning ervaren en of ze zich bewust zijn van de invloed die ze Teddy laten uitoefenen op hun kind.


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

Tijdens deze sprint heb ik verder gewerkt aan het adviesrapport. De nieuwe personality-functionaliteit heeft invloed op de ethische onderwerpen die ik hierin bespreek. Ook heb ik feedback verwerkt die ik van de docent heb ontvangen.

Een belangrijk risico is paternalistisch gedrag. De ouder kiest namelijk welke eigenschappen Teddy bij het kind moet stimuleren. Vervolgens probeert de AI het kind in deze richting te sturen.

Hierdoor ontstaat een probleem rondom de autonomie van het kind. Een kind tussen de 3 en 7 jaar kan nog niet goed overzien waarom Teddy bepaalde reacties geeft of waarom de AI steeds bepaald gedrag aanmoedigt.

Daarnaast speelt kwetsbaarheid een grote rol. Jonge kinderen kunnen de reacties van Teddy als betrouwbaar of vanzelfsprekend ervaren. Wanneer Teddy steeds probeert bepaalde eigenschappen te stimuleren, kan het kind beïnvloed worden zonder dat het zich daarvan bewust is.

Ik wil daarom in het adviesrapport benadrukken dat ontwikkelaars goed moeten nadenken over de invloed van prompts. De AI moet kinderen kunnen ondersteunen zonder hun gedrag volledig te sturen of de verwachtingen van ouders op te leggen.

Ook moet voor ouders duidelijk zijn welke invloed hun gekozen personality heeft. Alleen aangeven dat de keuze de persoonlijkheid van het kind niet bepaalt, is niet voldoende wanneer Teddy wel bewust probeert bepaalde eigenschappen te stimuleren.

## Kennistoets

Tijdens deze sprint heb ik ook de kennistoets gemaakt. Voor deze toets heb ik een **8 gehaald**. Hiermee kon ik controleren of ik de theorie en begrippen uit het vak goed begreep.

Een onderdeel dat hierbij terugkwam, was Research through Design. Hierbij leerde ik dat onderzoek niet alleen bedoeld is om een werkende oplossing of een beter product te maken, maar vooral om kennis te ontwikkelen waar anderen ook iets aan hebben.

Ik ben tevreden met mijn resultaat. De toets hielp mij om de theorie uit het vak nog eens te herhalen en beter te begrijpen hoe onderzoek en het maken van prototypes met elkaar samenhangen.


## Wat heb ik geleerd?

Tijdens deze sprint heb ik geleerd hoe ik een bestaande frontend kan combineren met een Python-server. Door Flask te gebruiken heb ik meer inzicht gekregen in hoe een webapplicatie opgebouwd kan worden en hoe verschillende pagina's via dezelfde server beschikbaar kunnen worden gemaakt.

Ook heb ik geleerd hoe ik met `localStorage` gegevens kan bewaren in de browser. Dit is een eenvoudige oplossing voor een prototype, maar ik begrijp nu ook beter dat deze oplossing niet automatisch geschikt is voor het opslaan van gevoelige gegevens in een echte toepassing.

Daarnaast heb ik geleerd dat een technische functionaliteit ook een grotere ethische betekenis kan hebben. De personality-keuze lijkt op het eerste gezicht een eenvoudige instelling voor ouders, maar heeft veel invloed op het concept. Teddy probeert namelijk bewust bepaalde eigenschappen bij een kind te stimuleren.

Dit heeft mij geholpen om de technische ontwikkeling beter te koppelen aan de ethische onderwerpen in mijn adviesrapport.

## Wat zou ik bij een volgende iteratie anders doen?

Tot slot zou ik meer aandacht besteden aan het testen met gebruikers. Vooral de vraag of ouders begrijpen dat ze met deze functie invloed kunnen uitoefenen op de ontwikkeling van hun kind, vind ik interessant.


[← Home](README.md) | [Sprint 1](sprint-1.md) | [Sprint 2](sprint-2.md) | [Sprint 3](sprint-3.md) | [Sprint 4](sprint-4.md)


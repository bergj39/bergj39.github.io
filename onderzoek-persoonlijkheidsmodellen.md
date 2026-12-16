
# Onderzoek naar persoonlijkheidsmodellen

## Aanleiding

Voor het Teddy-prototype wilde ik een functie maken waarmee ouders een persoonlijkheidsrichting voor hun kind kunnen kiezen. Op basis van deze keuze krijgt Teddy verschillende prompts. Deze prompts zijn bedoeld om bepaalde eigenschappen en gedragingen bij het kind te stimuleren.

Voordat ik een model koos, wilde ik onderzoeken welke bestaande persoonlijkheidsmodellen hiervoor bruikbaar zouden zijn. Ik heb drie modellen met elkaar vergeleken: DISC, MBTI en Big Five.

Ik heb hierbij niet onderzocht welk model de persoonlijkheid van jonge kinderen het beste kan vaststellen. Het doel was om te bepalen welk model het meest praktisch is voor mijn prototype. De belangrijkste criteria waren begrijpelijkheid voor ouders, het aantal keuzes, de vertaling naar AI-prompts en de technische haalbaarheid.

## 1. DISC

DISC bestaat uit vier gedragsstijlen:

- **D – Dominance:** directheid, zelfstandigheid en resultaatgerichtheid.
- **I – Influence:** enthousiasme, communicatie en sociale interactie.
- **S – Steadiness:** geduld, stabiliteit en samenwerking.
- **C – Conscientiousness:** zorgvuldigheid, structuur en nauwkeurigheid.

Een voordeel van DISC is dat het vier duidelijke stijlen heeft. Hierdoor kan ik iedere stijl een eigen set prompts geven. De ouder hoeft maar één van de vier opties te kiezen en Teddy kan vervolgens de bijbehorende eigenschappen stimuleren.

Een nadeel is dat vier stijlen niet alle eigenschappen van een kind kunnen beschrijven. Mensen kunnen kenmerken van meerdere stijlen hebben. De vier stijlen moeten daarom niet worden gezien als vaste persoonlijkheidstypes.

Voor mijn prototype is het vooral handig dat de vier stijlen eenvoudig te vertalen zijn naar verschillende soorten gedrag en prompts.

Bron: [DiSC Profile – The DiSC Styles](https://www.discprofile.com/disc-styles).

## 2. MBTI

MBTI staat voor Myers-Briggs Type Indicator. Dit model gebruikt vier combinaties van voorkeuren:

- **E / I:** Extraversion en Introversion.
- **S / N:** Sensing en Intuition.
- **T / F:** Thinking en Feeling.
- **J / P:** Judging en Perceiving.

Door deze combinaties ontstaan zestien mogelijke persoonlijkheidstypes, zoals ENFP, ISTJ en INFP.

Een voordeel van MBTI is dat het veel verschillende combinaties biedt. Hierdoor zou ik veel variatie kunnen aanbrengen in de prompts van Teddy.

Het nadeel is dat zestien verschillende types relatief veel werk opleveren. Voor iedere combinatie zou ik moeten bepalen welke eigenschappen Teddy moet stimuleren en welke prompts daarbij passen. Ook wordt de keuze voor ouders ingewikkelder, omdat zij meer informatie nodig hebben om de verschillende types te begrijpen.

Voor mijn prototype vind ik zestien opties daarom onnodig uitgebreid. Ik wil dat ouders snel een richting kunnen kiezen zonder eerst een uitgebreide persoonlijkheidstest te hoeven invullen.

Bron: [The Myers-Briggs Company – MBTI Step II Manual Supplement](https://www.themyersbriggs.com/-/media/Myers-Briggs/Files/Resources-Hub-Files/Practitioner-Resources/MBTI_StepII_Man_Supp.pdf).

## 3. Big Five

De Big Five beschrijft persoonlijkheid aan de hand van vijf brede eigenschappen:

- **Openness:** openstaan voor nieuwe ervaringen en nieuwsgierigheid.
- **Conscientiousness:** zorgvuldigheid en verantwoordelijkheid.
- **Extraversion:** sociale energie en contact met anderen.
- **Agreeableness:** vriendelijkheid en rekening houden met anderen.
- **Neuroticism:** gevoeligheid voor negatieve emoties en stress.

Een voordeel van de Big Five is dat het model met vijf afzonderlijke eigenschappen werkt. Hierdoor is er meer nuance mogelijk. Een kind hoeft bijvoorbeeld niet volledig sociaal of juist teruggetrokken te zijn. Verschillende eigenschappen kunnen naast elkaar bestaan.

Ook is er wetenschappelijk onderzoek naar het gebruik van Big Five-vragenlijsten bij kinderen en adolescenten. Een systematische review uit 2025 bespreekt verschillende vragenlijsten voor de leeftijdsgroep van ongeveer 7 tot 18 jaar. De onderzoekers benoemen ook beperkingen in de validiteit en betrouwbaarheid van sommige vragenlijsten.

Een nadeel voor mijn prototype is dat de Big Five minder eenvoudig in een paar vaste keuzes te verwerken is. Ik zou moeten bepalen hoe iedere eigenschap wordt ingesteld en hoe de verschillende combinaties worden vertaald naar prompts.

Voor mijn huidige prototype zou dit een uitgebreidere instellingenpagina en een complexere promptstructuur opleveren. De Big Five is dus zeker een interessant model, maar vraagt om een andere aanpak dan de vier vaste keuzes die ik voor Teddy wilde maken.

Bron: Vicentini, G., Raccanello, D., & Burro, R. (2025). *Self-Report Questionnaires to Measure Big Five Personality Traits in Children and Adolescents: A Systematic Review*. Scandinavian Journal of Psychology, 66(5), 627–653. [https://doi.org/10.1111/sjop.13110](https://doi.org/10.1111/sjop.13110).

## Vergelijking

Om de drie modellen beter met elkaar te kunnen vergelijken, heb ik verschillende criteria opgesteld. Ik heb ieder model een score van 1 tot 5 gegeven. Hierbij betekent 1 dat het model minder goed aansluit bij mijn prototype en 5 dat het model goed aansluit.

| Criterium | DISC | MBTI | Big Five |
|---|---:|---:|---:|
| Begrijpelijk voor ouders | 5 | 3 | 3 |
| Beperkt aantal keuzes | 5 | 2 | 4 |
| Makkelijk te vertalen naar prompts | 5 | 3 | 3 |
| Technisch haalbaar | 5 | 3 | 3 |
| Ruimte voor verschillende eigenschappen | 3 | 5 | 5 |
| **Totaal** | **23/25** | **16/25** | **18/25** |

De scores zijn mijn eigen inschatting op basis van de eisen van het prototype. Het zijn geen wetenschappelijke scores of resultaten uit een gebruikerstest.

## Conclusie

Uit de vergelijking kwam DISC voor mijn prototype als meest praktische keuze naar voren. Het model heeft vier duidelijke gedragsstijlen die eenvoudig uit te leggen zijn aan ouders en die ik goed kan vertalen naar verschillende promptsets voor Teddy.

MBTI biedt meer verschillende persoonlijkheidstypes, maar zestien opties maken de implementatie en de keuze voor ouders onnodig ingewikkeld. De Big Five biedt meer nuance, maar vraagt om een andere opzet waarbij eigenschappen afzonderlijk worden ingesteld.

DISC vormt voor dit prototype daarom een goede balans tussen overzichtelijkheid en technische haalbaarheid.

Dit betekent niet dat DISC wetenschappelijk het beste model is voor jonge kinderen. Ik gebruik het als inspiratie voor vier verschillende richtingen waarin Teddy gedrag kan stimuleren. De keuze van de ouder zegt dus niet wie het kind is, maar welke eigenschappen de ouder via Teddy wil aanmoedigen.

Juist dit laatste maakt de functie interessant voor het Dark Tech-project. Door ouders deze keuze te geven, kunnen zij via een AI-companion invloed proberen uit te oefenen op de ontwikkeling van hun kind.

## Bronnen

1. DiSC Profile. (z.d.). *The DiSC Styles*. https://www.discprofile.com/disc-styles
2. The Myers-Briggs Company. (z.d.). *MBTI Step II Manual Supplement*. https://www.themyersbriggs.com/-/media/Myers-Briggs/Files/Resources-Hub-Files/Practitioner-Resources/MBTI_StepII_Man_Supp.pdf
3. Vicentini, G., Raccanello, D., & Burro, R. (2025). *Self-Report Questionnaires to Measure Big Five Personality Traits in Children and Adolescents: A Systematic Review*. Scandinavian Journal of Psychology, 66(5), 627–653. https://doi.org/10.1111/sjop.13110

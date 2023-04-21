# Analyseren

Ik heb ervoor gekozen om een performance audit te doen op de website van Codepen: [Codepen](https://codepen.io/).

Ik heb de URL op de website van PageSpeed Insights ingevoerd en kreeg er het volgende resultaat uit: [Analyse](https://pagespeed.web.dev/analysis/https-codepen-io/5k9i1wngvi?form_factor=mobile).

![image](https://user-images.githubusercontent.com/101579892/233337708-f8a0a6b5-2e40-49b8-98e2-5ce16a40e980.png)



## Metrics analyse

### _Largest Contentful Paint (LCP)_

**Wat is het?**

Largest Contentful Paint

**Wat meet het?**

LCP raporteerd de rendertijd van het grootste item binnen de viewport. Een goede tijd is binnen 2,5 seconde, en langer dan 4 seconde is heel erg slecht.

**Hoe kunnen we het verbeteren?**

![image](https://user-images.githubusercontent.com/101579892/233333549-1e72ca2c-7bca-4a12-bada-c60d423676c5.png)

De pagina van codepen krijgt helaas een slechte score omdat de rendertijd hier 4,5 seconde is.

* Haal ongebruikte JS weg en stel het laden van scripts uit tot wanneer ze nodig zijn.
* Verwijder bronnen die weergave blokkeren
* Eerste reactietijd van de server verkorten
* Beperk of haal niet gebruikte CSS weg



### _Cumulative Layout Shift (CLS)_

**Wat is het?**

Cumulative Layout Shift

**Wat meet het?**

Deze meet visuele stabiliteit. Bijvoorbeeld of items op de pagina ineens verspringen. Dit kan heel frustrerend zijn, je klikt op een knop, maar omdat het ineens verspringt klik je op een andere knop waar je niet op wilde drukken.

**Hoe kunnen we het verbeteren?**

![image](https://user-images.githubusercontent.com/101579892/233333445-071c327d-c687-4e23-990d-2e8575b911d1.png)

We kunnen het verbeteren door:

* Geef images altijd een width en height.
* Geef advertenties, embeds en iframes ook altijd een width en height.
* Zorg ervoor dat er al tekst zichtbaar is ook als het lettertype nog geladen word. gebruik `font-display: swap;`.



### _First Contentful Paint (FCP)_

**Wat is het?**

First Contentful Paint

**Wat meet het?**

Dit meet hoe lang het duurt voordat het eerste item op de pagina geladen wordt zodat de gebruiker weet dat er geladen wordt en dat het bijvoorbeeld niet is vastgelopen.

In deze afbeelding hieronder is te zien dat de FCP in het 2e frame begint, hier is als eerste iets geladen.

![image](https://user-images.githubusercontent.com/101579892/233392091-5f25f6f0-4f08-4129-8634-7e7cf374fc87.png)


**Hoe kunnen we het verbeteren?**

![image](https://user-images.githubusercontent.com/101579892/233333649-8c2a43ab-ea5b-4012-99fa-3126f7408324.png)

* verwijder bronnen die de weergave blokkeren.
* Eerste reactietijd van server verkorten
* Beperk niet gebruikte CSS.



### _Speed Index (SI)_

**Wat is het?**

Speed Index

![image](https://user-images.githubusercontent.com/101579892/233393750-87d5b50c-a94c-4344-ad2f-7f43254f5792.png)


**Wat meet het?**

De speed index meet de totale tijd die nodig is om een webpagina te laden. Lighthouse doet dit in seconden.

**Hoe kunnen we het verbeteren?**

Deze metric verbeter je automatisch ook als je een van de andere metrics verbeterd.

### _Total Blocking Time (TBT)_

**Wat is het?**

Total Blocking Time

**Wat meet het?**

Het meet de laadreactie van een website. Het meet hoe niet interactief het is voordat het interactief word.

**Hoe kunnen we het verbeteren?**

Ik heb dit direct overgenomen uit de test, want ik snap het nog niet goed:

* primaire threadbewerkingen minimaliseren
* Verkort de JS uitvoeringstijd
* lange taken in primaire thread vermijden

## Opportunities & diagnostics

![image](https://user-images.githubusercontent.com/101579892/233405363-2bb85a1e-a88f-4684-9e38-79ce128fa526.png)

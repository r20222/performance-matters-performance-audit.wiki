## Analyseren

Ik heb ervoor gekozen om een performance audit te doen op de website van Codepen: [Codepen](https://codepen.io/).

Ik heb de URL op de website van PageSpeed Insights ingevoerd en kreeg er het volgende resultaat uit: [Analyse](https://pagespeed.web.dev/analysis/https-codepen-io/5k9i1wngvi?form_factor=mobile).

![image](https://user-images.githubusercontent.com/101579892/233337708-f8a0a6b5-2e40-49b8-98e2-5ce16a40e980.png)



### Metrics analyse

* _Largest Contentful Paint (LCP)_

**Wat is het?**

Largest Contentful Paint

**Wat meet het?**

LCP raporteerd de rendertijd van het grootste item binnen de viewport. Een goede tijd is binnen 2,5 seconde, en langer dan 4 seconde is heel erg slecht.

**Hoe kunnen we het verbeteren?**

![image](https://user-images.githubusercontent.com/101579892/233333549-1e72ca2c-7bca-4a12-bada-c60d423676c5.png)

De pagina van codepen krijgt helaas een slechte score omdat de rendertijd hier 4,5 seconde is.

* De rendertijd kan verbeterd worden door de afbeeldingen een juiste grootte te geven.
* Haal ongebruikte JS weg en stel het laden van scripts uit tot wanneer ze nodig zijn.
* Verwijder bronnen die weergave blokkeren
* Eerste reactietijd van de server verkorten
* Beperk of haal niet gebruikte CSS weg
* Lever afbeeldingen in moderne indelingen

* _Cumulative Layout Shift (CLS)_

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
* Verkort de JS uitvoer tijd.


* _First Contentful Paint (FCP)_

**Wat is het?**

**Wat meet het?**

**Hoe kunnen we het verbeteren?**

![image](https://user-images.githubusercontent.com/101579892/233333649-8c2a43ab-ea5b-4012-99fa-3126f7408324.png)


* _Speed Index (SI)_

**Wat is het?**

**Wat meet het?**

**Hoe kunnen we het verbeteren?**


* _Total Blocking Time (TBT)_

**Wat is het?**

**Wat meet het?**

**Hoe kunnen we het verbeteren?**
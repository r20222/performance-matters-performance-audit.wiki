## Analyseren

Ik heb ervoor gekozen om een performance audit te doen op de website van Codepen: [Codepen](https://codepen.io/).

Ik heb de URL op de website van PageSpeed Insights ingevoerd en kreeg er het volgende resultaat uit: [Analyse](https://pagespeed.web.dev/analysis/https-codepen-io/5k9i1wngvi?form_factor=mobile).

### Metrics analyse

* _Largest Contentful Paint (LCP)_

**Wat is het?**

Largest Contentful Paint

**Wat meet het?**

LCP raporteerd de rendertijd van het grootste item binnen de viewport. Een goede tijd is binnen 2,5 seconde, en langer dan 4 seconde is heel erg slecht.

**Hoe kunnen we het verbeteren?**

![image](https://user-images.githubusercontent.com/101579892/232777483-93a1a0fd-68b2-400e-8bd5-9b1b6688ce49.png)

De pagina van codepen krijgt helaas een slechte score omdat de rendertijd hier 4,5 seconde is.

* De rendertijd kan verbeterd worden door de afbeeldingen een juiste grootte te geven.
* Haal ongebruikte JS weg en stel het laden van scripts uit tot wanneer ze nodig zijn.
* Verwijder bronnen die weergave blokkeren
* Eerste reactietijd van de server verkorten
* Beperk of haal niet gebruikte CSS weg
* Lever afbeeldingen in moderne indelingen

* _Cumulative Layout Shift (CLS)_

**Wat is het?**

**Wat meet het?**

**Hoe kunnen we het verbeteren?**


* _First Contentful Paint (FCP)_

**Wat is het?**

**Wat meet het?**

**Hoe kunnen we het verbeteren?**


* _Speed Index (SI)_

**Wat is het?**

**Wat meet het?**

**Hoe kunnen we het verbeteren?**


* _Total Blocking Time (TBT)_

**Wat is het?**

**Wat meet het?**

**Hoe kunnen we het verbeteren?**
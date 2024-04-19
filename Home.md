![image](https://github.com/koeenm/-Sprint-10-break-the-web/assets/144009715/01226ee7-7b88-41b0-a22e-6684b3648568)


# Testbevindingen mobiel

## Performance test en internet snelheid

Als eerste kijken we naar de snelheid waarop de website word geladen. Ik gebruik deze site zelf best veel en ik heb zelf nooit problemen ervaren met deze site qua snelheid of iets dergelijks. Maar toch kwam er uit de [PageSpeed Insights](https://pagespeed.web.dev/) test een vrij slechte score op mobiel:

![image](https://github.com/koeenm/-Sprint-10-break-the-web/assets/144009715/ee0519ce-3e90-445b-9c47-fe4b6c139e55)

Om dit plaatje simpel uit te leggen: 

Het eerste punt 'FCP', ofwel First Contentful Paint, geeft de tijd hoelang het duurt om de eerste tekst of plaatjes weer te geven. De test geeft aan dat dit op mobiel 2.4 seconden duurt. Dat is niet gelijk heel slecht, maar er is vrij ruimte voor verbetering. 

Hierna krijg je het grootste plaatje of tekst dat ingeladen moet word, de test geeft aan hier 5,9 seconden over gedaan te hebben. Maar net als de first contentful paint heb ik bij deze largest contentful paint zelf geen probleem met de laadtijd van de website.

Wanneer je de website op een traag netwerk gebruikt, laad de footer eerst en dan verschillende andere sections. Geen goede layout shifts


# Testbevindingen desktop

![image](https://github.com/koeenm/-Sprint-10-break-the-web/assets/144009715/cc59874c-66ce-4263-9124-a4ee52eb7dd2)

Op desktop is de site een stuk sneller en gaat de score met ruim twintig omhoog. De eerst content staat nu in het groen en de grootste content in het oranje. Ook is de totale tijd tussen de eerste content en de mogelijkheid hiermee te interacten een stuk sneller dan eerst 5,300 ms naar 1,670 ms.

Met de Lighthouse test is de score van de performance wel een stuk sneller:

![image](https://github.com/koeenm/-Sprint-10-break-the-web/assets/144009715/51252553-d1dd-484d-9611-ca20d34ae596)

# JavaScript

Wanneer je de JavaScript uitzet op de website kan je niet meer met google, apple of facebook inloggen. 

![image](https://github.com/koeenm/-Sprint-10-break-the-web/assets/144009715/5874e2db-c6f7-4159-9301-eea69f6e669a)

De hoverdropdown om je catogerie uit te kiezen die werkt niet, maar je kan deze nog wel onderaan de pagina vinden

Maar wanneer ik filters wil gebruiken kan ik deze pop up niet openen, dus dan werkt de site niet echt

Met js:

![image](https://github.com/koeenm/-Sprint-10-break-the-web/assets/144009715/c9bf6c63-a363-4eeb-a4cb-4a2de6334801)

Zonder js:

![image](https://github.com/koeenm/-Sprint-10-break-the-web/assets/144009715/f0d98f55-dba4-4135-b5d5-e01fde0ac27f)

Daarbij worden de plaatjes op de site niet geladen, van de algemene content. Maar de kleding items die verkocht worden, die kan je nog wel zien

Met js:

![image](https://github.com/koeenm/-Sprint-10-break-the-web/assets/144009715/06c24768-f6c3-47b1-8a29-3317f1f71c1b)

Zonder js:

![image](https://github.com/koeenm/-Sprint-10-break-the-web/assets/144009715/6da438de-4cc4-492e-b1f6-5a7125260328)

# Adblocker

Qua snelheid merk ik geen verschil wanneer ik een adblocker aan of uit heb staan, ook is er niet sprake van een layout shift wanneer dit aan of uit staat aangezien er sowieso geen ads op deze site staan

### Smikkelhoekje

Met javascript:
![image](https://github.com/koeenm/-Sprint-10-break-the-web/assets/144009715/c08cc003-d32f-4ee9-92f5-384c6e743a2c)

Zonder javascript:
![image](https://github.com/koeenm/-Sprint-10-break-the-web/assets/144009715/5b8874bd-380b-4708-9acc-4ef4661f3b9d)







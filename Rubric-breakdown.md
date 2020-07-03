# Opdrachten
> Onderzoek minimaal twee ‘enhancements’. Dat betekent uitvogelen wat het voor impact heeft op de sites die je kent en normaal gebruikt. Zoek uit welke problemen ze kunnen veroorzaken (verzamel cijfers, meningen, ervaringen). Zoek uit hoe je dit kunt testen (hoe kun je een feature ‘uit zetten’). Beschrijf hoe je dit kan verbeteren.		

Zie [wiki: PE](https://github.com/deannabosschert/browser-technologies-1920/wiki/research).		

> Maak een demo op basis van een use case. Zorg dat alle gebruikers, met alle browsers, in iedere context minimaal de core functionaliteit te zien/horen/voelen krijgen.

> Bouw je demo in 3 lagen, volgens het principe van Progressive Enhancement.

Zie [project folder](https://github.com/deannabosschert/browser-technologies-1920).

> Gebruik als enhanced feature een (hippe, innovatieve, vooruitstrevende) Browser Technologie die je gaat onderzoeken op functionaliteit, toegankelijkheid en (browser) ondersteuning.

> Beschrijf de feature(s)/Browser Technologies, welke browser de feature(s) wel/niet ondersteunen, en de accessibility issues die zijn onderzocht. 		

# Projectvereisten
## Student kan de core functionaliteit van een use case doorgronden
Ik heb een set wireframes gemaakt en iteraties gemaakt hierin.
Basisfunctionaliteit is het kunnen invoeren van een dosis, met tijd en hoeveelheid.

## Toegankelijkheid: De user experience is goed
Ik heb rekening gehouden met b.v. kleurenblinden, slechtzienden of fel zonlicht. Het contrast is hoog genoeg. 

De letters zijn groot genoeg. De interactie en flow zijn duidelijk.
Er is getest met de kleurenblindheid-filter en de letters zijn ruim genomen.
![](https://paper-attachments.dropbox.com/s_E738BB6FFB4AEB2B6A43933E987688AE3C38F02D76F07524B4E0AA9AC643E50F_1593691673117_Screenshot+2020-07-02+at+14.07.48.png)

![](https://paper-attachments.dropbox.com/s_E738BB6FFB4AEB2B6A43933E987688AE3C38F02D76F07524B4E0AA9AC643E50F_1593691684654_Screenshot+2020-07-02+at+14.07.59.png)


> Verschillende toegankelijkheidprincipes zijn uitbundig onderzocht, getest en verbeterd.

Zie wiki voor onderzoek

## Readme: In de beschrijving van het project staat een probleemdefinitie, hoe het probleem is opgelost en een uitleg van de code.
Er staat een beschrijving van de core functionaliteit en hoe dit is opgelost.
Er staat een voorbeeld van hoe de inkomende data wordt behandeld.
Er staat een table of contents in en alles is op chronologische volgorde. Onderzoek is in de Wiki geplaatst.

Bovenstaande klopt allemaal.

> De functional/reliable, usable en pleasurable laag zijn beschreven. Hoe PE is toegepast is duidelijk uitgelegd.  Gebruikte features zijn beschreven en met behulp van bronnen onderzocht. "
Bronnen staan in de wiki.

## Student kan uitleggen wat Progressive enhancement is. 
> Student begrijpt de principes van Progressive Enhancement en hoe je dit kan toepassen. Student gebruikt goede voorbeelden om de principes uit te leggen. 

PE is een strategie (de enige juiste ook 👀 ) voor webdesign. Je begint met bouwen voor de basisfunctionaliteiten, en bouwt dan steeds verder uit. Content & functionality first, enzo.

Je focust dus op de HTML voor de core functionaliteiten en voegt dan de CSS toe als styling. Javascript kan hierna worden toegepast voor interactiviteit en andere dingen. Gelaagdheid! Cascading! Waterval! Zal ik een ppt maken?

Zie het als het maken van een taart: belangrijkste is dat de binnenkant gaar en te vreten is. Daarna maak je het mooi met een coating; chocola, glazuur, marsepein, whatever. Als je het toevallig in huis hebt, kun je er nog sprinkles enzo overheen gooien. Is irrelevant voor de smaal, maar maakt het nét wat leuker!

Ik vond bovenstaand voorbeeld overigens vet goed verzonnen van mezelf maar ik zocht net naar afbeeldingen over PE en het tweede resultaat ging over hetzelfde..

## Student laat zien hoe Progressive Enhancement toe te passen in Web Development
Code is niet meer zo rommelig
> De demo is keurig opgebouwd in 3 lagen, volgens het principe van PE. HTML werkt goed zonder JS (en CSS) en is goed semantisch. Er zijn nog enkele (kleine) issues in de code . 

## Student kan uitleggen wat Feature detection is.
> Student begrijpt de principes van Feature Detection en hoe je dit kan toepassen.  Student kan voorbeelden noemen van hoe Feature detection werkt en wat fallback is. 
 Staan veel voorbeelden in de wiki, maar ook hieronder in hoe ik het heb toegepast.

## Student laat zien hoe Feature Detection kan worden toegepast in Web Development
> Te weinig feature detection of het ontbreekt. Fallback op features zijn niet goed door- gedacht. User agent sniffing. Er zijn dependencies zonder fallback. Er is niet (goed) getest op verschillende browsers. Er worden features gebruikt die zelf ook weer een fallback nodig hebben. 

> De verschillende functionaliteiten worden getoond als een browser een gebruikte feature niet ondersteunt. Feature Detection ontbreekt op sommige plekken waardoor error zouden kunnen ontstaan in (oude) browsers. Er zijn nog enkele (kleine) issues in de code die verbeterd kunnen worden. 

Getest op oa Firefox, android, windows, zie subpagina:
![](https://paper-attachments.dropbox.com/s_E738BB6FFB4AEB2B6A43933E987688AE3C38F02D76F07524B4E0AA9AC643E50F_1593691959223_Screenshot+2020-07-02+at+14.11.49.png)
![](https://paper-attachments.dropbox.com/s_E738BB6FFB4AEB2B6A43933E987688AE3C38F02D76F07524B4E0AA9AC643E50F_1593691959248_Screenshot+2020-07-02+at+14.11.40+1.png)

<details>
  <summary><strong>Screenshots Android- Chrome</strong> (beetje groot, click to expand)</summary>

![](https://paper-attachments.dropbox.com/s_E738BB6FFB4AEB2B6A43933E987688AE3C38F02D76F07524B4E0AA9AC643E50F_1593692251009_file.jpeg)

![](https://paper-attachments.dropbox.com/s_E738BB6FFB4AEB2B6A43933E987688AE3C38F02D76F07524B4E0AA9AC643E50F_1593692260755_file.jpeg)
</details>


**CSS**

- Ik gebruik een gradient als background, wordt vaak wel maar niet altijd ondersteund, fallback is 1 kleur
![](https://paper-attachments.dropbox.com/s_6F5F5C3914B9B710EE6E207362D611A6BB7512E00F488CE37237A8F22CC69447_1593777586221_Screenshot+2020-07-03+at+13.59.42.png)


- rem is ook prima ondersteund, maar voor je oma die IE7 gebruikt is alles ook in px te vinden. ([https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Values_and_units](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Values_and_units))
![](https://paper-attachments.dropbox.com/s_6F5F5C3914B9B710EE6E207362D611A6BB7512E00F488CE37237A8F22CC69447_1593777632539_Screenshot+2020-07-03+at+14.00.29.png)

![](https://paper-attachments.dropbox.com/s_6F5F5C3914B9B710EE6E207362D611A6BB7512E00F488CE37237A8F22CC69447_1593777711302_Screenshot+2020-07-03+at+14.01.47.png)

- Custom font fallback is implemented naar fonts die vaak al aanwezig zijn op de pc van de client, en anders naar serif en sans serif
![](https://paper-attachments.dropbox.com/s_6F5F5C3914B9B710EE6E207362D611A6BB7512E00F488CE37237A8F22CC69447_1593777736300_Screenshot+2020-07-03+at+14.02.11.png)


**Javascript:**

- Ik gebruik ES6 maar is soms nog te nieuw; vandaar dat ik client-side `var` gebruik in plaats van `const`
![](https://paper-attachments.dropbox.com/s_6F5F5C3914B9B710EE6E207362D611A6BB7512E00F488CE37237A8F22CC69447_1593777754939_Screenshot+2020-07-03+at+14.02.30.png)

- LocalStorage met fallback
![](https://paper-attachments.dropbox.com/s_6F5F5C3914B9B710EE6E207362D611A6BB7512E00F488CE37237A8F22CC69447_1593777771049_Screenshot+2020-07-03+at+14.02.47.png)

- Ik gebruik client-side getElementByID; dit is ouder en wordt nét wat meer ondersteund.
![](https://paper-attachments.dropbox.com/s_6F5F5C3914B9B710EE6E207362D611A6BB7512E00F488CE37237A8F22CC69447_1593777824382_Screenshot+2020-07-03+at+14.03.27.png)
![](https://paper-attachments.dropbox.com/s_6F5F5C3914B9B710EE6E207362D611A6BB7512E00F488CE37237A8F22CC69447_1593777824391_Screenshot+2020-07-03+at+14.03.13.png)





> Er zijn nauwelijks tot geen issues in de code te vinden. De functionaliteiten zijn in detail uitgewerkt, met feature detetcion en fallbacks. Er is goed getest en goede code geschreven die het doet in 'alle' browsers.
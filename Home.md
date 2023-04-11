# Interactive functionality 

## Analyseren
Om te achterhalen wat mij allemaal te verwachten staat voor dit project ging ik de user story's bekijken die hierbij hoorde. Mijn user story is het tonen van de details van gezochten boeken en het kunnen van reserveren van boeken. Tijdens het reserveren moet ik ervoor zorgen dat de bezoeker een formulier van persoon gegevens moet invullen. Ook moet de gegevens daarvan naar de api gestuurtd worden.

## Ontwerpen

In de ontwerpfase bedenk en schets ik eerst wat ik ga maken. Voor deze opdracht doorloop ik meerdere keren de DLC omdat ik de functionaliteit in 3 lagen ga opbouwen, volgens het principe van Progressive Enhancement.

![foto-1](https://user-images.githubusercontent.com/112856021/230332485-7c971d67-34c4-4392-bacd-99e5718b6488.jpg)

De eerste stap is de bouw van de core functionality van mijn website. Hier zie je een overzicht van boeken die gegenereerd is doormiddel van de GET request. Als je op de reserveer button klikt word je doorgestuurd naar de 2de stap.

De tweede stap is het invullen van een formulier die gekoppeld is met nodejs en de server-side om het afhandelen van het posten van data. De formulier velden worden rood als waarschuwing in het geval je niet alle velden ingevuld hebt.

De laatste stap komt wanneer je de formulier succesvol hebt ingevuld. Zodra je namelijk de formulier succesvol heb ingevuld hebt en op reserveren klikt word je door gewezen naar een nieuwe pagina waar je te zien krijgt dat de afhankelijk succesvol is afgerond. Daarna word je weer doorgestuurd naar de homepagina.

## Bouwen

Eerst bouw ik de core functionality van je website in HTML en met behulp van formulieren en NodeJS, voor het server-side afhandelen van het posten van data. De nodejs heb ik vervolgens uit gecommend met de bijhorende uitleg daarbij.

Daarna voeg ik CSS toe voor feedback voor de gebruiker en om de huisstijl toe te passen. Waar ik vooral aan hield was de passende lettertype en kleuren van de huisstijl. 

Tot slot voeg ik client-side Javascript toe om de User Experience te verbeteren. Dit deed ik doormiddel van de overzicht pagina een slide show te maken. Dit maakt het voor de bezoeker veel prettiger om naar te kijken en gebruiken.

![image](https://user-images.githubusercontent.com/112856021/230337053-51234270-6f1e-4873-a9a8-115ed169d81d.png)

Hier zie je hoe ik doormiddel van nodejs de data verstuur die je invult bij het formulier naar de api. De api benoem ik bij de variabel postURL. Vervolgens doe ik een post request met Json. Hierin zeg ik dat de data in de body (het formulier) doorgestuurd moet worden naar de url (de api). Als dit gelukt is word je geredirect naar een nieuwe pagina genaamd succes.ejs. Hierin krijg je een berichtje te zien dat de afhankelijk succesvol is afgerond en word je vervolgens weer doorgestuurd naar de homepagina. 

## Integreren

Nadat ik klaar was met het bouwen ben ik het gaan uploaden in de GitHub desktop.

## Testen

Testen deden we in dit project doormiddel van verschillende manieren. 

Een manier daarvan is het testen van mijn website doormiddel van oude divices te gebruiken. Hiervoor heb ik een oude telefoon gebruikt. Tot verbazing had deze telefoon dezelfde uitkomsten als wanneer ik mijn website test op mijn laptop.

![28693cb0-2d54-49d3-b60b-869d16c4accd](https://user-images.githubusercontent.com/112856021/230345381-d75a8001-0edf-4ebc-a2d4-7d1e4b8cf42e.jpg)

Ook heb ik mijn website getest door meerdere browsers te gebruiken. Wat ik hierbij merkte is dat mijn website op Firefox een andere achtergrond kleur had. 

**C: Je kan ontwerpkeuzes, eigen ideeën en producten begrijpelijk overbrengen aan belanghebbenden**

Deze criteria betekend in mijn eigen woorden dat je doormiddel van deze criteria een beter beeld kan geven wat je bedoelingen en plannen zijn voor dit project.

Tijdens de sprint design review hebben we ook onze project gepresenteerd aan onze opdrachtgever. Hierin verwoorde ik ook duidelijk mijn ontwerpkeuzes, eigen ideeën en producten. Hierop reageerde mijn opdrachtgever met vragen en tips & tops. Hij vroeg soms waarom ik voor een idee heb gekozen, om hem een nog een beter beeld te geven legde ik uit waarom ik voor de ideeën koos en wat ik ermee wil bereiken.

## Sitemap & Control flow
Ik heb hier een control flow gemaakt om duidelijkheid te creëren hoe de pagina's lopen.

![foto-2](https://user-images.githubusercontent.com/112856021/231258419-765f6b4c-096e-4ede-9f46-de4f807f084b.jpg)

![foto-3](https://user-images.githubusercontent.com/112856021/231258430-df70ac6b-7ca8-4411-97d6-0447acfa9dc2.jpg)

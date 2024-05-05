## Week 1

In de eerste week hebben de opdracht uitgelegd gekregen. Ik heb er voor gekozen om een dashboard van een auto na te maken. Deze week heb ik dan ook gebruikt om uit te zoeken hoe ik dit ga doen en welke functies ik wil toevoegen.

Ik heb er voor gekozen om het interieur van eeen tesla te gebruiken. Een tesla heeft een simpel interieur met een groot scherm waar alles op gebeurd. Hier wil ik al mijn functies aan gaan toevoegen.

Als functies had ik voor nu bedacht om knipperlichten aan te kunnen zetten, de airco aan te kunnen zetten en een instrumentenkluster.

### Feedback gesprek

Tijdens het feedback gesprek met Sanne heb ik mijn idee met functies vertelt. Sanne vindt het een goed idee en is benieuwd hoe ik dit ga toepassen.

## Week 2

Naast werken aan de opdracht kan je jezelf inschrijven bij cursusen die gegeven worden. Deze week heb ik mee gedaan met een cursus waar we wat dieper in zijn gegaan op het 3D transformeren met CSS. Voor mijn eigen opdracht heb ik onder andere skew gebruikt om knoppen en schermen 3D passent te maken in het dashboard.

[Cursus transform](https://codepen.io/Jurien/pen/bGJpKgN) voor het gebruik van skew().

Ook ben ik deze week overgestapt van een Tesla naar een Porsche interieur. Dit omdat ik een knop aan het maken ben waarmee je gas kan geven. En dus de toeren van de motor omhoog gaan. Dit kan bij een tesla niet.

Daarnaast heb ik deze week het begin van de knipperlichten werkend gekregen. Je kan nu een radio butten aanklikken waardoor er een animatie start op twee plekken. 

### Feedback gesprek

Bij het feedback gesprek kwam naar voren dat ik eigenlijk een beetje achter begin te lopen. De functies die ik heb zijn erg beperkt en qua styling is er weinig verandert.

## Week 3

In week 3 heb ik alles wat ik tot nu toe heb gemaakt responsive gemaakt. Hier ben ik erg lang mee bezig geweest. Omdat ik al mijn functies op een vaste positie set in de afbeelding wil je niet dat de afbeelding zelf kleiner wordt. 

Het is me wel gelukt om het insturmentenkluster te maken. Hier zit nu een naald in die draaid op het moment dat je het gaspendaal indrukt.

### Feedback gesprek

Ook bij dit feedback gesprek was vooral de feedback dat ik aardig achterloop. En dat klopt ook, de afgelopen weken is er niet veel uit gekomen. De ideeën zijn er niet en het uitwerken van de ideeën die ik heb duren veel langer dan gedacht.

## Week 4 / herkansing

De laatste week van het vak heb ik gebruikt om wat functies toe te voegen. Ik heb bijvoorbeeld een svg gemaakt van het circuit van sandvoort. De svg heb ik op de plek gezet waar normaal het scherm in de auto zit. Wanneer je gas geeft zie je een rood bolletje over het circuit heen gaan.

### Eind gesprek

Ik ben wel naar het eindgesprek gegaan ondanks ik eigenlijk al wist dat ik het niet gehaald had. We hebben de punten besproken die ik nog miste en we hebben het er over gehad hoe ik de herkansing aan ga pakken. De komende vier weken zijn we gewoon bezig met de nieuwe vakken. Ik moet dus een manier gaan vinden waardoor ik meer tijd kan spenderen aan school.

### Herkansing

Voor de herkansing heb ik een aantal dingen aangepast en een aantal dingen toegevoegd. Wat onder andere miste was een titel. Voor de titel heb ik het fond Orbitron gebruikt. Dit font lijkt erg op het fond van porsche zelf. Daarnaast heb ik het fond zo gestyled dat het lijkt alsof het van metaal is. Net zoals op de auto zelf. Dit het ik gedaan door de titel een achtergrond met een verloop te geven. Vervolgens heb ik background-clib en text-fill-color gebruikt om er voor te zorgen dat de achtergrond de kleur van de tekst wordt.

Daarnaast heb ik nesting selectoren gebruikt. Dit is iets wat ik veel eerder had moeten doen. Het maakt het heel veel makkelijker om de juiste elementen aan te spreken binnen de HTML. Ook heb ik [:has()](https://developer.mozilla.org/en-US/docs/Web/CSS/:has) gebruikt om bepaalde animaties aan te roepen op het juiste moment. Waaronder de gevarenlichten. De gevarenlichten was eerst een checkbox zonder styling. Dit heb ik nu verandert naar een gevaren driehoek net zoals dat het hoort in een dashboard van een auto. Omdat je de checkbox zelf niet meer ziet wil je wel feedback krijgen dat hij aangeklikt is of niet. Hiervoor heb ik gebruik gemaakt van een [svg shadow](https://css-tricks.com/adding-shadows-to-svg-icons-with-css-and-svg-filters/) en positie die aanpast worden wanneer de status van de checkbox verandert.

```css
main:has(input[type="checkbox"]:checked) section > section:nth-child(3) label {
    top: 804px;
    filter: drop-shadow(0px 0px 0px rgb(255 0 0));
}
```

Tijdens de feedback kwam ook naar voren dat het circuit niet echt op zijn plek zat. Dit had niet echt toegevoegde waarde op de plek van het scherm. Ik heb deze functie nu toegevoegd aan het instrumentenkluster naast de toerenteller. Dit is iets wat je in echte auto's ook terug vindt. Op de plek waar het circuit zat laad ik nu een iframe in van de radio 538. Het gave hiervan is dat je dus op mijn dashboard live naar de radio kan luistern. Dit komt veel meer tot zijn recht omdat je dit in het echt ook op die plek bediend.

En als laatst heb ik het stuur vrijstaand gemaakt om deze vervolgens over het instrumentenkluster heen te zetten. Dit maakt het dashboard echt af. Daarnaast geeft dit een mooi diepte effect in het dashboard.

En als laatst heb ik [@layers](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer) gebruikt in mijn CSS. Hiermee maak je lagen in je css bestand waardoor je voorkomt dat css elkaar overschijft. CSS die in de ene laag zit kan dus niet de css van de andere laag overschijven als deze specifieker is. De volgorde die nu wordt aangehouden is van boven naar beneden. De laaste layer is dus het belangrijkst. Ik heb twee lagen toegevoegd op de zelfde manier als hoe de html is opgebouwd. De eerste laag is het instrumentenkluster zelf. Dan komt de png van het stuur die niet in een laag hoeft omdat het maar een onderdeel is. Als laatst komt de laag met alle inputs voor het bedienen van het dashboard.



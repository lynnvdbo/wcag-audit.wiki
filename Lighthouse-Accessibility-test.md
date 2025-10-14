#  Lighthouse Accessibility test

https://www.dechocotoko.com/

De score van de Accessibility test op de website van de Chocotoko is 74%.

<img width="974" height="265" alt="Scherm­afbeelding 2025-10-14 om 13 01 28" src="https://github.com/user-attachments/assets/adb9549d-8e87-4c70-9c78-e6280fb0dd8b" />


## De volgende belangrijke bevindingen uit de test die zijn gekomen zijn:

### **1. [user-scalable="no"] wordt gebruikt in het <meta name="viewport">-element of het kenmerk [maximum-scale] is kleiner dan 5.**

<img width="744" height="331" alt="Scherm­afbeelding 2025-10-13 om 12 30 36" src="https://github.com/user-attachments/assets/eb085d97-cb62-4e16-958a-da9dcd7b23ef" />


<img width="773" height="101" alt="Scherm­afbeelding 2025-10-13 om 12 35 50" src="https://github.com/user-attachments/assets/7bad6edd-7dbc-4424-86c1-ce009e6c2a04" />

     Gebruikers die slecht kunnen zien hebben nu niet de mogelijkheid om in te zoomen. 
     Dus de oplossing is om niet gebruik te maken van maximun scale en user scalable.            


### **2. Achtergrond- en voorgrondkleuren hebben niet voldoende contrastverhouding.**
    
<img width="781" height="489" alt="Scherm­afbeelding 2025-10-13 om 12 13 51" src="https://github.com/user-attachments/assets/e7ec3045-f89c-416c-ac6a-c5ef8bd2f974" />

     Dit houdt in dat de twee kleuren die ze gebruiken niet samen een goed contrast hebben.
     Hierdoor kan de tekst bijvoorbeeld op de pagina wegvallen in de achtergrond.
     Dus voor hun is nu de oplossing is om een donkere kleur te gebruiken voor de tekst zodat het opvalt en niet weg valt. 
     En van te voren gebruik maken van een kleuren contrast tester.

### **3. Links hebben geen herkenbare naam**

<img width="736" height="483" alt="Scherm­afbeelding 2025-10-13 om 12 14 06" src="https://github.com/user-attachments/assets/3eb44ce7-d6cc-4f4a-94f7-85ccbb050c30" />

     Linkjes hebben niet een duidelijke herkenbare naam, waardoor dat onhandig is.
     De oplossing is om de namen van te veranderen naar bijvoorbeeld 'logochocotoko' en 'winkelwagenicon' 
    
### **4. Koptekst elementen staan ​​niet in een aflopende volgorde**`

<img width="743" height="377" alt="Scherm­afbeelding 2025-10-13 om 12 22 21" src="https://github.com/user-attachments/assets/a7889268-729d-4727-9bec-2d15206ceb09" />

     Er is een een een H element overgeslagen, er is gebruik gemaakt van een H1, H2 en H5, maar H3 en H4 zijn overgeslagen. 
     De oplossing is om na de H2 een H3 en H4 toe te passen en daarna pas een H5, dus op volgorde.

# Handmatige test

### **1. Keyboard**

Wanneer je gaat tabben op de website dan gebeurt er wel wat, maar meer offscreen, want je kan niet zien welke dingen hij selecteert en soms na een tijdje tabben dan verandert de pagina.

### **2. Screen readere**

Ze maken goede gebruik van de alt tekst bij een afbeelding.
De voice over doet het goed op de website.

### **3. Interactive elements**

De links in het menu hebben ze onderscheidt door als je er over heen hovert de tekst een andere kleur wordt, maar verder op de pagina is het niet heel duidelijk bij andere linkjes dat je er op kan klikken. Hetzelfde geld voor de knoppen op een knop na verandert er niks als je er op hovert, je kan er dus niet uithalen dat het een knop is. Bij de afbeeldingen kan je wel duidelijk zien als je op de hoverstand bent dat je op de afbeelding kan klikken. Het zwarte muis pijltje verandert wel naar een wit handje als er een mogelijkheid is om ergens op te klikken.

![IMG_8546](https://github.com/user-attachments/assets/0e26c9a7-ed3b-4493-b8dc-d4294053cb9e)
<img width="366" height="261" alt="Scherm­afbeelding 2025-10-14 om 21 39 19" src="https://github.com/user-attachments/assets/fae76406-bf8e-4ab2-a8cd-8a43d87d4e57" />
<img width="343" height="57" alt="Scherm­afbeelding 2025-10-14 om 21 47 07" src="https://github.com/user-attachments/assets/5696f3ff-ff68-4f70-94f2-23b9f11675bf" />

Om goed onderscheidt te maken, kunnen ze een underline bijvoorbeeld toevoegen aan linkjes als je met je muis eroverheen hovert en een knop een andere kleur maken, waardoor de gebruiker weet dat het een knop is.

### **4. Headings and landmark**

Op de website is er gebruik gemaakt van de H1-h6 hiërarchie alleen niet op de goede volgorde.
De Koppen zijn duidelijk te zien en H1, maar ze hebben in de footer ook H1 staan, alleen is de grootte in px kleiner, Het is handig om dan voor deze kopjes een ander H te koppelen.


<img width="692" height="310" alt="Scherm­afbeelding 2025-10-14 om 22 07 11" src="https://github.com/user-attachments/assets/06375839-0871-47d2-bb4c-806c3292a689" />
<img width="351" height="263" alt="Scherm­afbeelding 2025-10-14 om 22 07 00" src="https://github.com/user-attachments/assets/bc04a3c0-bc98-4375-8c6e-a8f414a423e2" />

Qua Oriëntatiepunten gebruiken ze geen main, wel een header en footer en nav.







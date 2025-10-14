#  Lighthouse Accessibility test

https://www.dechocotoko.com/

De score van de Accessibility test op de website van de Chocotoko is 74%.

<img width="974" height="265" alt="Scherm­afbeelding 2025-10-14 om 13 01 28" src="https://github.com/user-attachments/assets/adb9549d-8e87-4c70-9c78-e6280fb0dd8b" />


## De volgende belangrijke bevindingen uit de test die zijn gekomen zijn:

**1. [user-scalable="no"] wordt gebruikt in het <meta name="viewport">-element of het kenmerk [maximum-scale] is kleiner dan 5.**

<img width="744" height="331" alt="Scherm­afbeelding 2025-10-13 om 12 30 36" src="https://github.com/user-attachments/assets/eb085d97-cb62-4e16-958a-da9dcd7b23ef" />


<img width="773" height="101" alt="Scherm­afbeelding 2025-10-13 om 12 35 50" src="https://github.com/user-attachments/assets/7bad6edd-7dbc-4424-86c1-ce009e6c2a04" />

     Gebruikers die slecht kunnen zien hebben nu niet de mogelijkheid om in te zoomen. 
     Dus de oplossing is om niet gebruik te maken van maximun scale en user scalable.            


**2. Achtergrond- en voorgrondkleuren hebben niet voldoende contrastverhouding.**
    
<img width="781" height="489" alt="Scherm­afbeelding 2025-10-13 om 12 13 51" src="https://github.com/user-attachments/assets/e7ec3045-f89c-416c-ac6a-c5ef8bd2f974" />

     Dit houdt in dat de twee kleuren die ze gebruiken niet samen een goed contrast hebben.
     Hierdoor kan de tekst bijvoorbeeld op de pagina wegvallen in de achtergrond.
     Dus voor hun is nu de oplossing is om een donkere kleur te gebruiken voor de tekst zodat het opvalt en niet weg valt. 
     En van te voren gebruik maken van een kleuren contrast tester.

**3. Links hebben geen herkenbare naam**

<img width="736" height="483" alt="Scherm­afbeelding 2025-10-13 om 12 14 06" src="https://github.com/user-attachments/assets/3eb44ce7-d6cc-4f4a-94f7-85ccbb050c30" />

     Linkjes hebben niet een duidelijke herkenbare naam, waardoor dat onhandig is.
     De oplossing is om de namen van te veranderen naar bijvoorbeeld 'logochocotoko' en 'winkelwagenicon' 
    
**4. Koptekst elementen staan ​​niet in een aflopende volgorde**`

<img width="743" height="377" alt="Scherm­afbeelding 2025-10-13 om 12 22 21" src="https://github.com/user-attachments/assets/a7889268-729d-4727-9bec-2d15206ceb09" />

     Er is een een een H element overgeslagen, dus er is gebruik gemaakt van een H1, H2 en H4, maar H3 is overgeslagen. 
     De oplossing is na H2 een H3 toe te voegen.

# Handmatige test

**1. Keyboard**`

Wanneer je gaat tabben op de website dan gebeurt er wel wat, maar meer offscreen, want je kan niet zien welke dingen hij selecteert en soms na een tijdje tabben dan verandert de pagina.

**2. Screen readere**`

De screen reader test die leest de tekst voor

**3. Interactive elements en headings and landmark**`

Bij Interactieve elementen zoals links en knoppen verandert het zwarte pijltje in een wit handje als je op de hoverstand bent.

In het menu verandert de tekst naar roze als je erop hovert. En bij sommige knoppen verandert er niet zo veel, waardoor je dus als gebruijer niet goed weet of het een knop is.
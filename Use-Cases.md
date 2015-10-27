Use cases för minlista.se beskrivs nedan.

#UC1: Registrera ny användare
##Huvudscenario

1. Startar när an användare vill skapa en egen sida.
2. Systemet frågar efter ett namn.
3. Användaren matar in ett namn och klickar på "Skapa din listsida!".
4. Systemet sparar användaren och tilldelar den en unik url.
5. Systemet gör en redirect till användarens unika url, och presenterar ett välkomstmeddelande.

## Alternativa scenarion
* 3a. Användaren lämnar fältet för namn tomt och klickar på "Spara!".
   1. Systemet sparar användaren utan ett namn.
* 3b. Användaren skriver in html-taggar och klickar på "Spara!".
   1. Systemet rensar bort html-taggarna och sparar övrigt innehåll som en punkt.

#UC2: Besök personlig sida
## Villkor
* Användaren är registrerad och har en unik url. Se UC1.

##Huvudscenario
1. Startar när användaren vill besöka sin personliga sida.
2. Användaren anger sin unika url i webbläsaren.
3. Systemet läser in det unika id:t som finns i url:en.
4. Systemet visar användarens personliga sida.

## Alternativa scenarion
* 3a. Systemet kan inte matcha det personliga id:t i url:en mot en existerande användare.
   1. Systemet skickar användaren till startsidan minlista.se.

#UC3: Lägg till post till generell lista
##Villkor
* Användaren är registrerad och har en unik url. Se UC1.
* Användaren besöker sin personliga sida. Se UC2.

##Huvudscenario
1. Startar när användaren vill lägga till en post till sin generella lista.
2. Systemet presenterar ett formulär för att lägga till post till listan.
3. Systemet ber om innehåll till posten.
4. Användaren fyller i innehållet och klickar på "Spara!".
5. Systemet sparar posten.
6. Systemet gör en redirect till användarens personliga sida, där posten nu finns tillagd i listan.

##Alternativa scenarion
* 4a. Användaren klickar på "Spara!" utan att fylla i något i formuläret.
   1. Systemet presenterar felmeddelandet "Du angav inte något innehåll. Prova igen!".
* 4b. Användaren skriver in html-taggar och klickar på "Spara!".
   1. Systemet rensar bort html-taggarna och sparar övrigt innehåll som en punkt.

#UC4: Ta bort punkt från generell lista
##Villkor
* Användaren är registrerad och har en unik url. Se UC1.
* Användaren besöker sin personliga sida. Se UC2.
* Användaren har lagt till minst en post i sin generella lista. Se UC3.

##Huvudscenario
1. Startar när användaren vill ta bort en post i sin generella lista.
2. Systemet presenterar en knapp för att redigera sin personliga lista.
3. Användaren klickar på "Redigera listan".
4. Systemet laddar om sidan och visar information om hur en post raderas, samt en knapp för att gå tillbaka.
5. Användaren klickar på den post den vill ta bort.
6. Systemet raderar posten, och stannar kvar i redigeraläge för generell lista.
7. Användaren klickar på "Tillbaka" för att komma tillbaka till sin personliga sida.

#UC5: Lägg till länk i länklista
##Villkor
* Användaren är registrerad och har en unik url. Se UC1.
* Användaren besöker sin personliga sida. Se UC2.

##Huvudscenario
1. Startar när användaren vill lägga till en länk till sin länklista.
2. Systemet presenterar ett formulär för att lägga till en länk till länklistan.
3. Systemet ber om url till länken.
4. Användaren fyller i url:en och klickar på "Spara!".
5. Systemet sparar länken.
6. Systemet gör en redirect till användarens personliga sida, där länken nu finns tillagd i länklistan.

##Alternativa scenarion
* 4a. Användaren klickar på "Spara!" utan att fylla i något i formuläret.
   1. Systemet presenterar felmeddelandet "Du angav ingen länk. Prova igen!".
* 4b. Användaren skriver in html-taggar och klickar på "Spara!".
   1. Systemet rensar bort html-taggarna och sparar övrigt innehåll som en länk.

#UC6: Ta bort länk från länklista
##Villkor
* Användaren är registrerad och har en unik url. Se UC1.
* Användaren besöker sin personliga sida. Se UC2.
* Användaren har lagt till minst en länk i sin länklista. Se UC5.

##Huvudscenario
1. Startar när användaren vill ta bort en länk i sin länklista.
2. Systemet presenterar en knapp för att redigera länklista.
3. Användaren klickar på "Redigera länkar".
4. Systemet laddar om sidan och visar information om hur en länk raderas, samt en knapp för att gå tillbaka.
5. Användaren klickar på den länk den vill ta bort.
6. Systemet raderar länken, och stannar kvar i redigeraläge för länkar.
7. Användaren klickar på "Tillbaka" för att komma tillbaka till sin personliga sida.
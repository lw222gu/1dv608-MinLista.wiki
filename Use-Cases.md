Use cases för minlista.se beskrivs nedan.

#UC1: Registrera ny användare
##Huvudscenario

1. Startar när an användare vill skapa en egen sida.
2. Systemet frågar efter ett namn.
3. Användaren matar in ett namn och klickar på "Skapa din listsida!".
4. Systemet sparar användaren och tilldelar den en unik url.
5. Systemet gör en redirect till användarens unika url, och presenterar ett välkomstmeddelande.

#UC2: Användaren besöker sin personliga sida, via sin unika url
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

#UC3: Användaren vill lägga till en punkt i sin generella lista
##Villkor
* Användaren är registrerad och har en unik url. Se UC1.
* Användaren besöker sin personliga sida. Se UC2.

##Huvudscenario
1. Startar när...
2. 
3. 
4. 
5. 

##Alternativa scenarion
* 

#UC4: Användaren vill ta bort en punkt från sin generella lista
##Villkor
* Användaren är registrerad och har en unik url. Se UC1.
* Användaren besöker sin personliga sida. Se UC2.
* Användaren har lagt till minst en punkt i sin generella lista. Se UC3.

##Huvudscenario
1. Startar när...

##Alternativa scenarion
* 

#UC5: Användaren vill lägga till en länk i sin länklista

#UC6: Användaren vill ta bort en länk från sin länklista
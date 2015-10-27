Nedan beskrivs testfall för minlista.se
# T 1.1, navigera till minlista.se
Normal navigering till sidan. Sidan visas.

## Input
* Navigera till sidan, minlista.se

## Output
* Sidan visas med ett välkomstmeddelande: "Välkommen till Min lista! Här kan du skapa just listor. En lista för lite vad som helst, och en lista med länkar du vill ha nära tillhands. Fyll i ditt namn till höger och klicka på den stora knappen så är du igång. Kom ihåg att spara adressen du länkas vidare till - det är nämligen så du kommer åt dina listor senare. Ett tips är att spara den som startsida i webbläsaren, eller som ett bokmärke.".
* Formulär för att fylla i namn visas, samt en knapp med texten "Skapa din listsida!".

![](https://github.com/lw222gu/1dv608-ILikeIt/blob/master/Test%20case%20images/1.1.png)

# T 1.2, registrera en användare med namn
Kontrollera att en användare kan skapas med namn.

## Input
* Testfall T 1.1
* Fyll i namnet "Lisa" i formuläret.
* Klicka på "Skapa din listsida!".

## Output
* En redirect sker till en personlig url.
* Url:ens query string har en parameter enligt url=unik-länk. Exempelvis minlista.se/index.php?url=562fc25696c99. 
* Texten "Hej Lisa! Här hittar du din lista och din länksamling." visas.
* Till vänster visas: 
   * Formulär för att skapa poster i den generella listan.
   * Texten "Du har inte sparat något i listan ännu. Lägg till poster ovan.".
* Till höger visas:
   * Formulär för att lägga till länkar till länklistan.
   * Texten "Du har inte sparat några länkar ännu. Lägg till länkar ovan.".

![](https://github.com/lw222gu/1dv608-ILikeIt/blob/master/Test%20case%20images/1.2.png)

# T 1.3, registrera en användare utan namn
Kontrollera att en användare kan skapas utan ett namn.

## Input
* Testfall T 1.1
* Lämna formuläret tomt.
* Klicka på "Skapa din listsida!".

## Output
* En redirect sker till en personlig url.
* Url:ens query string har en parameter enligt url=unik-länk. Exempelvis minlista.se/index.php?url=562fc25696c99. 
* Texten "Hej! Här hittar du din lista och din länksamling." visas.
* Till vänster visas: 
   * Formulär för att skapa poster i den generella listan.
   * Texten "Du har inte sparat något i listan ännu. Lägg till poster ovan.".
* Till höger visas:
   * Formulär för att lägga till länkar till länklistan.
   * Texten "Du har inte sparat några länkar ännu. Lägg till länkar ovan.".

![](https://github.com/lw222gu/1dv608-ILikeIt/blob/master/Test%20case%20images/1.3.png)

# T 1.4, registrera en användare med otillåtna tecken tar bort de otillåtna tecknen
Kontrollera att en användare kan skapas även om den skrivit taggar i namnfältet, men att taggarna tas bort.

## Input
* Testfall T 1.1
* Fyll i namnet "`<p>Lisa</p>`" i formuläret.
* Klicka på "Skapa din listsida!".

## Output
* En redirect sker till en personlig url.
* Url:ens query string har en parameter enligt url=unik-länk. Exempelvis minlista.se/index.php?url=562fc25696c99. 
* Texten "Hej Lisa! Här hittar du din lista och din länksamling." visas.
* Till vänster visas: 
   * Formulär för att skapa poster i den generella listan.
   * Texten "Du har inte sparat något i listan ännu. Lägg till poster ovan.".
* Till höger visas:
   * Formulär för att lägga till länkar till länklistan.
   * Texten "Du har inte sparat några länkar ännu. Lägg till länkar ovan.".

![](https://github.com/lw222gu/1dv608-ILikeIt/blob/master/Test%20case%20images/1.4.png)

# T 2.1, navigera till personlig sida med korrekt url fungerar
Kontrollera att en registrerad användare kan navigera till sin personliga sida.

## Input
* Användaren anger sin personliga url, exempelvis minlista.se/index.php?url=562fc25696c99

## Output
* Texten "Hej Lisa! Här hittar du din lista och din länksamling." visas.
* Till vänster visas: 
   * Formulär för att skapa poster i den generella listan.
   * Texten "Du har inte sparat något i listan ännu. Lägg till poster ovan.", alternativt en lista av poster (beroende på om användaren sparat några poster sen tidigare).
* Till höger visas:
   * Formulär för att lägga till länkar till länklistan.
   * Texten "Du har inte sparat några länkar ännu. Lägg till länkar ovan.", alternativt en lista av länkar (beroende på om användaren sparat några länkar sen tidigare).

# T 2.2, navigera till personlig sida med felaktig url fungerar inte
Kontrollera att det inte går att navigera till en användarsida som inte finns registrerad.

## Input
* Användaren anger en felaktig url, exempelvis minlista.se/index.php?url=Lisa

## Output
* Se output för testfall T 1.1. (Användaren skickas till minlista.se.)

# T 3.1, lägg till post till generell lista
Kontrollera att det är möjligt att lägga till post till generell lista.

![](https://github.com/lw222gu/1dv608-ILikeIt/blob/master/Test%20case%20images/3.1.png)

## Input
* Testfall T 2.1
* Användaren fyller i "Lämna in projekt" i formuläret till vänster och klickar på "Spara!".

## Output
* Texten "Hej Lisa! Här hittar du din lista och din länksamling." visas.
* Till vänster visas: 
   * Formulär för att skapa poster i den generella listan.
   * En lista med posten "Lämna in projekt".
* Till höger visas:
   * Se output testfall T 2.1.

# T 3.2, lägg till tom post till generell lista fungerar inte.
Kontrollera att det inte är möjligt att lägga till en tom post till generell lista.

## Input
* Testfall T 2.1
* Användaren lämnar formuläret till vänster tomt och klickar på "Spara!".

## Output
* Texten "Hej Lisa! Här hittar du din lista och din länksamling." visas.
* Till vänster visas: 
   * Texten "Du angav inte något innehåll. Prova igen!".
   * Formulär för att skapa poster i den generella listan.
   * Texten "Du har inte sparat något i listan ännu. Lägg till poster ovan.", alternativt en lista av gamla poster (beroende på om användaren sparat några poster sen tidigare).
* Till höger visas:
   * Se output testfall T 2.1.

# T 3.3, lägg till post med otillåtna tecken till generell lista tar bort otillåtna tecken
Kontrollera att det inte är möjligt att lägga till en post som innehåller otillåtna tecken till generell lista.

## Input
* Testfall T 2.1
* Användaren fyller i "`<p>Lämna in projekt</p>`" i formuläret till vänster och klickar på "Spara!".

## Output
* Texten "Hej Lisa! Här hittar du din lista och din länksamling." visas.
* Till vänster visas: 
   * Formulär för att skapa poster i den generella listan.
   * En lista som innehåller minst posten "Lämna in projekt".
* Till höger visas:
   * Se output testfall T 2.1.

# T 4.1, ta bort punkt från generell lista fungerar
Kontrollera att en post från generella listan kan tas bort.

## Input
* Testfall T 2.1
* Testfall T 3.1
* Användaren klickar på knappen "Redigera listan".
* En ny vy visas med meddelandet "Här kan du välja att ta bort något ur listan genom att klicka på det nedan.".
* Användaren klickar på posten "Lämna in projekt".

## Output
* Användaren befinner sig fortfarande i redigeravyn, men posten "Lämna in projekt" har försvunnit från listan.

# T 5.1, lägg till länk till länklista fungerar
Kontrollera att det är möjligt att lägga till en länk till länklistan.

## Input
* Testfall T 2.1
* Användaren fyller i "webbprogrammerare.se" i formuläret till höger och klickar på "Spara!".

## Output
* Texten "Hej Lisa! Här hittar du din lista och din länksamling." visas.
* Till vänster visas: 
   * Se output testfall T 2.1.
* Till höger visas:
   * Formulär för att lägga till länkar till länklistan.
   * En lista med länken "webbprogrammerare.se".

![](https://github.com/lw222gu/1dv608-ILikeIt/blob/master/Test%20case%20images/5.1.png)

# T 5.2, lägg till tom länk till länklistan fungerar inte.
Kontrollera att det inte är möjligt att lägga till en tom länk till länklistan.

## Input
* Testfall T 2.1
* Användaren lämnar formuläret till höger tomt och klickar på "Spara!".

## Output
* Texten "Hej Lisa! Här hittar du din lista och din länksamling." visas.
* Till vänster visas: 
   * Se output testfall T 2.1.
* Till höger visas:
* Texten "Du angav ingen länk. Prova igen!".
   * Formulär för att lägga till länk i länklistan.
   * Texten "Du har inte sparat några länkar ännu. Lägg till länkar ovan.", alternativt en lista av länkar (beroende på om användaren sparat några länkar sen tidigare).

# T 5.3, lägg till länk med otillåtna tecken till länklista fungerar inte tar bort otillåtna tecken.
Kontrollera att det inte är möjligt att lägga till en länk som innehåller otillåtna tecken till länklista.

## Input
* Testfall T 2.1
* Användaren fyller i "`<p>webbprogrammerare.se</p>`" i formuläret till höger och klickar på "Spara!".

## Output
* Texten "Hej Lisa! Här hittar du din lista och din länksamling." visas.
* Till vänster visas: 
   * Se output testfall T 2.1.
* Till höger visas:
   * Formulär för att lägga till länkar i länklistan.
   * En lista som innehåller minst länken "webbprogrammerare.se".

# T 6.1, ta bort länk från länklista fungerar
Kontrollera att en länk från länklistan kan tas bort.

## Input
* Testfall T 2.1
* Testfall T 5.1
* Användaren klickar på knappen "Redigera länkar".
* En ny vy visas med meddelandet "Här kan du välja att ta bort en länk genom att klicka på den nedan.".
* Användaren klickar på länken "webbprogrammerare.se".

## Output
* Användaren befinner sig fortfarande i redigeravyn, men länken "webbprogrammerare.se" har försvunnit från listan.
# Lektionslogg: 

5/2
Idag har jag arbetat med det grundläggande "skalet" till sidan. Detta innefattar att jag skapat forms, en databas (som jag kommer uppdatera) och arbetat lite med CSS för huvudsidan. Jag håller just nu på att fixa forms för användare att registrera sig. 

12/2 
Idag har jag fortsatt på koden för att kunna logga in på sidan. Min plan är att jag kommenterar bort den koden när jag sedan går "tillbaka" för att jobba på huvudsidan för enkelhetens skull, alltså ser jag inga problem med att få gjort det nu direkt. Jag har även gjort gjort lite mer CSS idag, främst för inloggningssidan. 

19/3
Idag arbetade jag med bilderna i artiklarna först och främst. Det är dessa som visas upp i shoppen där användarna ska kolla efter en gitarr de vill köpa. Problemet var att hitta en metod att anpassa bilderna till deras respektive box i gridsystemet. Eftersom de hade olika storlekar går det inte att manuellt göra en anpassning som blir bra för samtliga bilder. Jag använde därför flexbox, justify content center och align items center på artiklarna och därefter satte jag en max width och height på bilderna för att de skulle bli lite luftigare i boxarna. Detta blev en bra lösning. Fortsatt jobb är att göra någon sorts knapp att lägga till artiklarna i en varukorg dit man sedan kan navigera för att göra sitt köp. Jag tänker att jag förmodligen ska fixa en ny get route för detta.  

23/4
Idag har jag kopplat formuläret för köpknapparna till en tabell i databasen som gör att information om vilken gitarr man tryckt på sparas i tabellen. Jag arbetade också på att sedan hämta datan ur den tabellen för att kunna visa på "checkout-sidan", vilket inte är helt klart än. 

26/3
Idag började jag arbeta med databasen för att kunna loopa fram produkterna (gitarrerna) man ska kunna köpa. Jag lade till "guitars" under products i databasen och de har även unika id för varje produkt. Tanken är sedan att datan från tabellen ska hämtas i app.rb och användas i en slim-fil för att kunna loopa fram produkterna som sedan ska bli en länk man kan klicka på och ta en vidare till en köpsida. Idag började jag hämta tabellen från db browser i app.rb och kommer fortsätta därifrån nästa vecka. 

16/4
Idag har jag gjort ett formulär för varje artikel (gitarrerna) som har varsitt id och är en submitknapp som ska leda till att man kan köpa produkten. Sedan gjorde jag en "seed-sida" vars syfte är att rensa databasen på dess products och sedan lägga till varje gitarr med deras respektive id, namn samt bildsökväg. Denna tabellen kommer jag sedan hämta i ruby för att skicka vidare när användaren klickar på köp på någon av gitarrerna. 
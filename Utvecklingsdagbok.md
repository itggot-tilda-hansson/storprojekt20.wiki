## 23 april 2020
### Vad har jag gjort idag?
Idag har jag fixat problemet jag hade förra vecken med yardoc, vet inte va problemet var men nu fungerar det så att jag är nöjd. Har även fixat lite små problem så som password men även försökt att göra en before do vilket jag inte riktigt fick fungerande. Till sist spelade jag in en film på sidan och dess funktioner till inlämningen. 
### Vad har jag haft för problem?
before do blocket och loppar i model.rb
### Nästa vecka? 
Inlämning söndag, komplettering/fixa små saker. 

## 16 april 2020
### Vad har jag gjort idag?
Börjat på yardoc men också överfört SQL kod från app.rb till model.rb. Men även löst lite små problem så so att när man till exempel ska söka på den artist och den inte finns i databasen har jag idag fixat att man får ett felmeddelande.
### Vad har jag haft för problem?
Har haft problem med lita av överföringen av SQL kod då jag inte får det att fungera vid en lopp vilket jag använder på två ställen. Har även haft problem med yardoc då jag har installerat men kommandotolken säger att jag inte har gjort det. 
### Nästa vecka?
Fixa yardoc, små problem och försöka fixa mina loppar till mobel.rb. 

## 2 april 2020
### Vad har jag gjort idag?
Idag har jag bland annat tittat närmare på restful routes och efter detta ändrat namn på några av mina slim sidor, till exempel har jag ändrat namnet på min top fem till favorit artister då jag valde att inte bara göra top fem. Har även gjort ett ER diagram och börjar att skapa en model.rb
### Vad har jag haft för problem?
Är osäker på om jag har gjort rätt vid mitt ER diagram och också att hur man gör vid model.rb för att få det att fungera.
### Nästa vecka?
Fortsätta med att försöka överföra SQL kod från app.rb till model.rb och få detta fungera.   

## 19 mars 2020
### Vad har jag gjort idag?
Idag har jag försökt att göra att man kan ta bort artister från sina favoritartister.
### Vad har jag haft för problem?
Jag lyckas inte bara ta bort en artist för det som händer nu är att alla artister tas bort och vet just nu inte hur jag ska lösa detta. 
### Nästa vecka?
Försöka lösa detta problem men även börja lägga över kod i model.rb.  

## 12 mars 2020
### Vad har jag gjort idag?
Idag har jag löst ett av problemen som jag hade förra veckan att lösa vinnar sidan. Detta löstes enkelt genom att bara spara databasen som jag hade glömt att göra. Har även strukturerat upp lite i min databas då jag innan hade en tabell med årets artister och en sida med vinnare, genom att sätta alla dessa i en tabell och sätta där om artisten har vunnit eller inte. Genom att göra detta kan man också göra en relationstabell då en låt kan ha flera artister. 
### Vad har jag haft för problem?
Har haft problem med att organisera i min databas då det vid två tillfällen försvann och att jag fick börja skriva om vilket tog lite tid. 
### Nästa vecka?
Genom feedback ska jag utveckla. Döpa om .slim, Admin, Radera, Många till många med låtarna, utveckla ER 

## 27 feb 2020
### Vad har jag gjort idag?
Idag har jag löst problemet med att man kan trycka in checkbox och att man kan göra sin topfem sida/ sina favorit artister. Detta han jag löst genom att result = params.keys för att se om checkbox är "on" eller "off" för att med params föra vidare artistId till nästa sida med en array med namn på de artister som man har tryckt i. 
### Vad har jag haft för problem?
Hade problem mad att när jag skulle skriva ut de artister som man hade tryckt i skrev de ut en hel hach och inte bara namnet. Detta löstes genom att e.first['name'] i each loopen. Har även hart problem att jag skulle vilja lägga en blank rad på topfem sidan men detta fungerar inte så form inte fattar att det är ett form, så vet för tillfället inte hur jag ska lösa detta. Sista problemet är att min vinnar sida inte fungerar och vet inte hur detta ska kunnas lösa. 
### Nästa vecka?
Lösa så att vinnar sidan ska fungera.  

## 20 feb 2020
### Vad har jag gjort idag?
Idag har jag fortsatt med att göra min top fem lista. Har haft mycket problem den det då det är svårt att med input type="checkbox" name="#{user['artistid']}" = user["name"] att föra med fem olika. Detta gör att jag nog kommer att ändra att man bara kan välja en favorit artist. Har även börjat att lägga in alla vinnarlåtar + artister från 2001-2019 i min databas.
### Vad har jag haft för problem?
Har hart problem med checkbox då man enligt internet behöver js för att lösa det.  

## 6 feb 2020
### Vad har jag gjort idag?
Nu fungerar både mitt login och registrering och har även gjort min artistlista, har därför lagt in de flesta artister i databasen 
### Vad har jag haft för problem?
Har hart problem med att göra min login och ut sida genom att if session[:id] == nil inte fungerade till en början. Har även börjat på min top fem sida och genom att (input type="checkbox" name="#{user['artistid']}" = user["name"] ) för att få boxar man kan klicka in för att välja ut sina top fem artister. 
### Nästa vecka?
Fortsätta med artisterna i databasen och min top fem sida.  


## 30 jan 2020
### Vad har jag gjort idag?
Idag har jag gjort färdigt mitt registrerings system men även börjat med ER diagram och lägga in artister i min databas. 
### Vad har jag haft för problem?
Har haft problem med att två av mina formulär då det både finns registrering och login på samma slim sida och att när jag skulle registrera en användare blev användarnamn tomt och lösenordet tomt medans mitt confirm_password är det lösenordet som jag skrev in. Min slim fil trodde då att detta var ett och samma formulär och därmed det toma ruterna vid login blev mitt användarnamn och lösenord. Detta problem löstes genom att ta bort < och /> vid forms. 
### Vad ska jag göra nästa vecka?
Försöka göra färdigt login system men även fortsätta med att lägga in artister till min databas.     

## 23 jan 2020
### Vad har jag gjort idag?
Idag har jag fortsatt att med att göra mitt logga in system men även registreringen. Har haft en massor problem som jag inte har lyckas lösa till exempel att en sak som fungerade förra veckan var att använda min att mig av password = params["password"] mm. Så när jag skriver p "password är #{password}" så är den tom. Detta gör att min registrering inte fungerar. Har även försökt att göra felmeddelande då man skriver in bland annat fel lösenord vilket även detta inte fungerar. Har inte riktigt börjat med mitt ER diagram än      
### Vad hade jag för problem?
Redan nämnt tidigare man hade massor problem med inloggning och registrering samt felmeddelande.  
### Nästa vecka?
Börja med ER diagram samt försöka lösa alla problem som jag har haft. 


## 17 jan 2020
### Vad har jag gjort idag?
Idag har jag börjat med mitt projekt och kommit på lite olika idéer. Tillslut kom jag på att jag skulle göra en sida för musik och artister där man kan vara utloggad och se alla artister och så kan man vara inloggad där man kan skapa sina topp fem artister. Började idag med all göra ett registrerings sida och att det läggs in i en databas.
### Vad hade jag för problem? 
Komma på vad jag ska göra och hade även problem med att jag glömde spara databasen vilket gjorde att min sida inte hittade den. 
### Nästa vecka?
ER  


Welcome to the storprojekt20 wiki!

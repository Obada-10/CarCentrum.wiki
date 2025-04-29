Haalbaarheid, privacy en security

Projectnaam: MakersMarkt
Klas: TTSDB-LG-WEB-N
Opdrachtnemer: Amjad, Obada en Szymon
Datum: 10-03-2025


• Technologie:

De gebruikte technologie is eenvoudig te implementeren. Er wordt gebruikgemaakt van
databases voor gebruikers en items en frameworks zoals HTML en CSS voor de frontend en PHP
voor de backend. Dit sluit aan bij de vereisten van MakersMarkt voor een gebruiksvriendelijk
systeem voor makers en kopers.
• Tijd: De basisfunctionaliteiten, zoals gebruikersregistratie, login en productcatalogusbeheer,
kunnen binnen de beschikbare tijd worden ontwikkeld. Eventuele extra functionaliteiten, zoals
het notificatiesysteem, kunnen later worden toegevoegd.
• Modulaire opbouw: Door het systeem modulair te ontwikkelen, kan het eenvoudig worden
uitgebreid met bijvoorbeeld moderatietools of extra beveiligingsmaatregelen.
`


Privacy in het ontwerp

Gegevens die worden verzameld en de redenen daarvoor:
• Gebruikersgegevens: MakersMarkt verzamelt e-mail, gebruikersnaam en wachtwoord om
accountregistratie en -beheer mogelijk te maken.
• Portfolio en productinformatie: Makers kunnen een portfolio aanmaken met hun
handgemaakte producten, inclusief productnaam, beschrijving en specificaties.
• Transacties: Het systeem registreert bestellingen en winkelkredieten om een veilig
handelsplatform te garanderen.
Maatregelen om de hoeveelheid verzamelde gegevens te minimaliseren:
• Data minimalisatie: Alleen essentiële gegevens worden verzameld. Er worden geen onnodige
persoonlijke gegevens opgeslagen.
Maatregelen om de privacy van gebruikers te beschermen:
• Veiligheid van gegevens: o Wachtwoorden worden versleuteld opgeslagen met een hashingalgoritme. o Gegevens worden alleen via een versleutelde verbinding verstuurd (HTTPS).
• Informatie voor gebruikers: o Bij registratie krijgen gebruikers een privacybeleid te zien,
waarin wordt uitgelegd welke gegevens worden verzameld en waarom.


Security in het ontwerp

Maatregelen om data te beveiligen tegen ongeoorloofde toegang:
• Wachtwoorden: Worden versleuteld opgeslagen zodat alleen de gebruiker toegang heeft tot
het eigen wachtwoord.
• Beveiligde verbindingen: Alle communicatie verloopt via een beveiligde HTTPS-verbinding om
onderschepping te voorkomen.
• Authenticatie: Makers en kopers kunnen veilig inloggen met hun eigen inloggegevens.
Toegangscontrole zorgt ervoor dat gebruikers alleen hun eigen gegevens kunnen bekijken.
Maatregelen om het ontwerp te beschermen tegen beveiligingsrisico's:
• SQL-injectie voorkomen: Door het gebruik van veilige programmeertechnieken zoals prepared
statements.
• Toegangscontrole: Er zijn verschillende rollen: o Maker: Kan producten uploaden en beheren.
o Koper: Kan producten bekijken, kopen en beoordelen. o Moderator: Kan producten en
accounts controleren op kwaliteit en authenticiteit.
Maatregelen voor veilige login en autorisatie:
• Login: Gebruikers loggen in met een unieke gebruikersnaam en wachtwoord. Na authenticatie
is toegang tot specifieke gegevens en acties binnen hun rol mogelijk.
• Rolgebaseerde toegang: Verschillende gebruikersrollen krijgen toegang tot specifieke functies
en data.
• Automatische moderatie: Berichten met externe links worden gemarkeerd voor moderatie om
misbruik te voorkomen.


Toekomstige verbeteringen

• Betere beveiliging: Implementatie van tweefactorauthenticatie (bijvoorbeeld via SMS of een
app) voor extra veiligheid.
• Logging: Het toevoegen van een auditlog-systeem om verdachte activiteiten bij te houden.
• Uitbreiding van het notificatiesysteem: o Makers ontvangen meldingen over bestellingen en
reviews. Kopers kunnen de status van hun bestellingen volgen.
• Moderatieverbeteringen: o Moderatoren krijgen betere zoek- en filteropties om ongepaste
inhoud snel te detecteren en te verwijderen.



ERD voorbeeld
![image](https://github.com/user-attachments/assets/72dca5e5-81dd-4692-b4a8-1c3ba84ec8e9)


Activiteitendiagrammen voorbeeld
![image](https://github.com/user-attachments/assets/bd9db2ff-3f18-4d08-a15f-f4b0a8f04293)

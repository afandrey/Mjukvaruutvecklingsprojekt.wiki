ID | Namn | Typ | Status | Beskrivning | Prioritet | Beroende 
-- | ---- | --- | ------ | ----------- | --------- | ------- 
1  | Visionsdokument | Projektkrav | Klart | Skriva ett visionsdokument för projektet | 1 | Ej beroende
2  | Product Backlog | Projektkrav | Klart | Skapa product backlog för projektet | 1 | Ej beroende
3  | Material | Projektkrav | Klart | Ta reda på vilka tekniker som behövs, research om projektet. | 1 | Ej beroende
4  | Dokumentation | Projektkrav | Påbörjad | Håll dokumentationen uppdaterad under projektet. | 1 | Ej beroende
5  | Skapa en webbsida | Funktionellt krav | Klart | Skapa webbsida med design och olika sidor | 1 | Ej beroende
6.1 | Resultat | Funktionellt krav | Klart | Mall för startlistor | 1 | Beroende av 5
6.2 | Resultat | Funktionellt krav | Klart | Kunna uppdatera startlistor med resultat | 2 | Beroende av 6.1
6.3 | Resultat | Funktionellt krav | Klart | Visa gamla resultat | 2 | Beroende av 5
7.1 | Blogg | Funktionellt krav | Klart | Kunna skapa blogginlägg | 1 | Beroende av 5 
7.2 | Blogg | Funktionellt krav | Ej klar | Kunna kommentera blogginlägg | 2 | Beroende av 7.2
7.3 | Blogg | Funktionellt krav | "Klart" | Kunna gilla blogginlägg | 3 | Beroende av 7.2
8 | Galleri | Funktionellt krav | Klart | Galleri med några få bilder som byter automatiskt | 2 | Beroende av 5
9.1 | Chatt | Funktionellt krav | Ej påbörjad | Skapa en chatt | 3 | Beroende av 5 
9.2 | Chatt | Funktionellt krav | Ej påbörjad | Kunna ange användarnamn i chatten | 3 | Beroende av 9.1
10 | Databas | Funktionellt krav | Klart | Skapa en egen databas med mongoDB | 1 | Ej beroende
11 | Säkerhet | Kvalitetskrav | Ej klar | Gör vissa delar "privata" | 2 | Ej beroende
12 | Responsiv design | Kvalitetskrav | Klart | Gör hela webbsidan responsiv i design. Anpassad för dator, mobil och surfplatta | 1 | Ej beroende
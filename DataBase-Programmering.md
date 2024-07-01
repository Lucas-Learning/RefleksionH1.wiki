## CRUD
CRUD står for Create, Read, Update og Delete. Du kan sæt parameter til være af de her, så den kun skal gør sådan, hvis noget bestemt er tilstedet. Det er de 4 betingelser man skal have for at kun lave og håndtere en data elementar. 
| Syntax | Description |
| :---| :---: |
|Create|Skabe data, databser, tabels osv.|
|Read|Man kan læse hvad der er i databasen|
|Update|Du kan redigere på databasen|
|Delete|Det kan slet noget fra databasen|
## Relationer
Der er tre relationer. En til en relation, en til mange og mange til mange relation. En til en er når en række i en tabel er forbundet med kun en række i anden tabel. Hvis vi har to tabeller: "Person" og "Pas". Hver person kan kun have et pas, og den unik pas kan kun tilhører en person.
En til mange relation er, når en række i en tabel er forbundet til flere rækker i en anden tabel. Vi kan forestil at vi har to tabeller: "kunde" og "ordre". En kunde kan have flere ordrer, men hver af disse ordrer tilhører kun til den bestemt kunde. En mange til mange relation betyder, at flere rækker i en tabel kan være forbundet med flere rækker i en anden tabel. Hvis vi har to tabeller: "Studerende" og "Kursus". En studerende kan tilmelde sig til flere kurser, og hvert kursus kan have mange studerende. En eksempel kun være en orders tabel der har en CustomerID, OrderID
## Primary keys og Foreign Keys
En primary key er en unique identifier for være eneste ny record i en tabel. En foreign key er en field i en tabel der refererer til en primary key i en anden tabel. En eksempel kun være en orders tabel der har OrderID, CustomerID og produktID. I den her tilfæld vil CustomerID være en foreign key fra Customers table, som indholder informationer fra den bestemte customer, sådan noget som navn, telefon number og adresse.
![image](https://github.com/Lucas-Learning/RefleksionH1/assets/116639501/cdae0656-4f5b-4b40-9d4a-0ea9bab5d715)
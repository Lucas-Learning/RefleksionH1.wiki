## Klasser, Instancer og Typer
Klasser kan blive set som en blueprint, hvor alle properties, og fiels og methods bliver opretede. Klasser kan have access modifiers som public, internal og private. Der er også noget der hedder abstract klasser og interfaces. Klasser og interfaces er også det man kalder for reference typer.  
En value type er når den type holder noget data indfor sit egen memory rum.Vi kan tage int i = 100; som eksempel. Systemet vil gem 100 i det memory rum der er blevet lavet til variablen i.Det vil sige at variablerne af disse typer vil indhold værdier direkte. Det vil være sådan noget som int, byte, double, long, osv.
Klasser har noget der hedder en constructor, som bliver kaldt være gang den bestemt klasse bliver instanceret. En instance er når man kalder på en bestemt klasse i en anden klasse `Person p = new Person();` Det er syntaxen for koden, som man skal skrive hvis man vil instancer en klasse. Klasser er en af de basele koncepter til objekt orienteret programmering, og det vigtig at man for en god fortåelse af, hvordan de virker.
```C#
internal class Person // class
{
public int Number {get; set;} //property

 public Person()//constructor
  {
    Console.WriteLine("Hello");
  }
}
//I en anden .cs fil
class Program
{
  static void Main(string[] args)
  {
    Person p = new Person(); //instance
    p.Number = 2; //kalder på propertien og giver den en værdi
    Console.WriteLine(p.Number);
  }
}
```
## Metoder og Access Modifers
I klasser og instancer snakkede jeg om en constructor det bliver kaldt være gang der bliver opretede en ny instancs af klassen. Metoder er noget kode der kun bliver kørt, hvis man kalder på det. Metoder kan have noget der hedder parameter, som er data der skal blive sendt til metoden for den kan kører. Metoder er gode fordi så behøver man ikke og skrive det sammen kode flere gang, men i stedet kan kalde på en metode fra en bestemt klasse. De kan også være staticts, og metoder har også retur typer. Hvis en metode hedder void, så retuner den ikke nogen værdier. En metode kan hed bool, int, string osv. De kan også have access modifiers ligesom en klasse. Det er 4 forskellige access modifiers: `private`, `internal`, `public` og `protected`.
| Syntax | Description |
| :---| :---: |
|Private|Noget kode der kun kan bruges indfor den sammen klasse|
|Public|Når noget er public, så kan alle klasser se det.|
|Internal|Kan kun bruges i den sammen assembly, som kan oversættes til projekt.|
|Protected|Kan bruges indfor den sammen klasse eller i en klasse der har inheriteret fra denne klasse.|
## Properties and Fields
Fiels og methods er det man kalder for class members. Vi har lige lært at man kun kan access private kode indfor den sammen klasse, men nogen gange har vi bruge for at gå ind og ændre på det alligvel. Det er hvor vi bruger properties.
```C#
class Person
{
  private string name; // field

  public string Name   // property
  {
    get { return name; }   // get method
    set { name = value; }  // set method
  }
}
```
Get metoden returner værdien på name, mens Set metoden sætter value til field variablen. Og value keyword representer den value vi giver til Name, af så propertien. Det her er kaldt for encapsulation, og det kan gøre koden mere sikkert og nemmere at justere.   

## HTML
En hjemmeside er opbygget er forskellige sprog. HTML står for strukturen af hjemmesiden. Html kode kan blive opdelt i forskellige divs og sections. En html fil kan bestå af forskellige links, billeder, tekst og CSS(**customization**). der er også class atributen i html. Det gør så vi kan peje på noget i css eller javascript. Flere elementer i html kan have den sammen klasse. 
```html 
<link rel="stylesheet" href="./css/layout.css">
<body>
    <div class="wrapper">
        
        <header class="page-head">
            <a href="index.html">
                <div class="logo">
                </div>
                </a>
            <nav class="navigation">
                <a href="./Medlemmer.html" class="itemNav">Medlemmer</a>
                <a href="./Live.html" class="itemNav">Live</a>
                <a href="./Merchandise.html" class="itemNav">Merchandise</a>
                <a href="./Info.html" class="itemNav">Info</a>
            </nav>
        </header>
        <main class="content">
            <section class="left">
                <h1>The Band spiller op</h1>
                <br><br>
                <p>
                    The Band er et rock band med base i det århusianske musik-miljø som spiller koncerter i hele skandinavien. 
                </p><br>
                <p>The Band blev etableret i 2007 som ungdomsband i Århus. Vi har udgivet to full-length albums og 5 ep’er.Vi udgav vores første album i 2013. I 2015 fulgte album nummer to. Det er vores ambition at udgive en ep hvert halve år. 
                </p><br>
                <p>Vores seneste ep udkom i starten af 2018. Vi elsker at spille live og vi glæder os til at se jer til en af efterårets koncerter. 
                </p>

            </section>
            <section class="right">
                <img src="./img/theband.jpg"width="700px">
            </section>
```
## CSS
CSS står for cascading style sheet, og det er hvad man bruger til at style vores web page. Jeg skrive hvad min body skal bestå af, og hvor stor min min header 1 skal være. Efter har jeg brugt en . , og grunden til at man skriver det foran er fordi det er syntaxen, hvis man vil kald på en class.
```css
body{
    background-color: lightgrey;
    line-height: 1.5;
}
h1{
    font-size: 260%;
}
.wrapper{
    max-width: 1200px;
    height: 100vh;
    background-color: white;
    margin: auto;
    display: flex;
    flex-direction:column;
    font-family: Arial, Helvetica, sans-serif;
    
}
```
## JavaScript
JavaScript er noget vi skal have om i hovedforløb 2, men jeg synes det er vigtig at få snakkede en lille smule om det. JavaScript er den mest populært sprog i verden. Den arbejder sammen med html, som definerer hvad der skal være på web page. CSS, som vi bruger til at specificier layouten på web pagen. Og til aller sidst JavaScript, som håndtere opførgelsen af web pagen.
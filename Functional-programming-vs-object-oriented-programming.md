### Wat is het? 


### Wat wordt nu het meeste gebruikt in Javascript en waarom?
Javascript is een vrij te interpreteren programmeertaal waarin...

### Wat zijn beweegredenen om functional of object oriented programming?
Het een is niet perse beter dan het andere. Het is alleen een andere manier van programmeren waarbij je een andere codestructuur naleeft. Bij OOP is het idee dat objecten gebruik maken van inheritance. Volgens onderstaand artikel is het probleem met OOP op den duur dat het idee van inheritance en het daarmee overerven van methods voor onverwachte uitkomsten kan zorgen.

Daarom is het paradigma van FP in het leven geroepen. FP bevat het principe waarbij je niks overerft en waarbij je data niet mutate, maar er pure functies zijn die nieuwe data creëren. 

[Reference: OOP & FP: Pro's and cons](https://medium.com/@darrickmckirnan/object-oriented-programming-oop-functional-programming-what-are-they-the-pros-and-cons-11f98a971e38)


Mutable immutable

Push, pop etc zijn methods die direct de originele data transformeert. Dat is wat je met functional programming zo min mogelijk wilt.

Een veel betere optie is om map, filter etc te gebruiken omdat de originele array dan ongemoeid wordt gelaten. In plaats daarvan returnen dat soort Higher order functions een nieuwe array zonder enige moeite. Je hoeft nu ook niet meer een lege array aan te maken om die bv. op te vullen door over een bestaande array to for-loopen. 

### ES6 

```

Map

```

```
Filter 
reject
```
```
Reduce

```

### Declarative & Imperative


https://flaviocopes.com/javascript-functional-programming/
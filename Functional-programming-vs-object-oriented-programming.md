### Wat is het? 
Javascript is een vrij te interpreteren programmeertaal. Daarbinnen staat iedereen in principe vrij in wat voor paterns of manieren zij gebruiken om de taal te schrijven. Natuurlijk heb je wel best en bad practises. Er zijn ook manieren die veel gebruikt worden om te programmeren in Javascript. Zoals OOP (object oriented programming) en functional programming. Kort gezegd is OOP het gebruik maken van objecten en onderliggende objecten die eigenschappen overerven. Dit kan op den duur wat complex worden en daarom hebben ze de functional approach in het leven geroepen. Op de functional manier verander je zo min mogelijk aan de orginele data en maak je juist nieuwe data van de originele data.

### Wat zijn beweegredenen om functional of object oriented programming?
Het een is niet perse beter dan het andere. Het is alleen een andere manier van programmeren waarbij je een andere codestructuur naleeft. Bij OOP is het idee dat objecten gebruik maken van inheritance. Volgens onderstaand artikel is het probleem met OOP op den duur dat het idee van inheritance en het daarmee overerven van methods voor onverwachte uitkomsten kan zorgen. Daarom is het paradigma van FP in het leven geroepen. FP bevat het principe waarbij je niks overerft en waarbij je data niet mutate, maar er pure functies zijn die nieuwe data creëren. 

[Reference: OOP & FP: Pro's and cons](https://medium.com/@darrickmckirnan/object-oriented-programming-oop-functional-programming-what-are-they-the-pros-and-cons-11f98a971e38)

### Voorbeelden
Push, pop etc zijn methods die direct de originele data transformeert. Dat is wat je met functional programming zo min mogelijk wilt.

Een veel betere optie is om map, filter etc te gebruiken omdat de originele array dan ongemoeid wordt gelaten. In plaats daarvan returnen dat soort Higher order functions een nieuwe array zonder enige moeite. Je hoeft nu ook niet meer een lege array aan te maken om die bv. op te vullen door over een bestaande array to for-loopen. 

### ES6 methods op arrays die een nieuwe array returnen

```javascript 
const array = [1, 2, 3, 4, 5];
const newArray = array.map(( item )=>{
  return item * 2;
})
console.log(newArray)
// result = [2, 4, 6, 8, 10]

```

```javascript
const filterArray = newArray.filter((item){
  return item > 4;
})

console.log(filterArray)
// result = [6, 8, 10]

```

## Method op array die kan evaluaten naar één value 
```
const total = newArray.reduce((acc, num)=>{
  return acc + num;
} )

// result = 30

```

**Resources**

https://flaviocopes.com/javascript-functional-programming/
(https://medium.com/@darrickmckirnan/object-oriented-programming-oop-functional-programming-what-are-they-the-pros-and-cons-11f98a971e38
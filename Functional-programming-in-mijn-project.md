## Hoe heb ik dat aangepakt? 
Eerst wilde ik graag het fetchen functioneel maken. Daarom heb ik gekeken naar de stappen die ik had gebruikt om data te fetchen en om te zetten naar JSON. Dit stond eerst allemaal in één function.

## Hoe heb ik het toegepast?


```javascript

export async function runQuery(url, query){

        let req = fetch(url+"?query="+ encodeURIComponent(query) +"&format=json");

        let response = await req;
        console.log(response)
        
        let data = await response.json();
        
        return data;
}
```
De bovenstaande functie bevat de volgende stappen:
* Het samenstellen van jouw endpoint dmv. url(endpoint) en query
* Het awaiten van de promise van de fetch die daarna wordt gedaan
* Het parsen van de string response naar daadwerkelijke JSON
* Het returnen van de JSON

Dit zijn 4 stappen en die zijn heel specifiek. Het is naar mijn mening een "impure" function. Als ik nou wel iets wil fetchen maar er iets heel anders mee wil doen? Wat nou als ik na het fetchen iets anders terug wil krijgen dan JSON. Dan moet ik nieuwe functies schrijven waardoor mijn code alles behalve "dry" wordt. Dan ben ik keer op keer aan het herhalen en in functional programming en programming in het algemeen wil je het principe "don't repeat yourself" juist toepassen.

Daarom ben ik stap voor stap gaan kijken hoe ik de stappen kan onderverdelen in functies.

### Stap 1: CreateQuery
```javascript

function createQuery( url, query){
    return url+"?query="+ encodeURIComponent(query); 
}

```

In de bovenstaande functie tover ik een opgegeven url en query om naar een url waarmee ik de gewenste resultaten kan fetchen. Wat er anders is dan bij de runQuery functie is dat ik in deze functie nog niet het ```=json``` format toevoegt aan de url. Dat kan namelijk in de volgende functie, maar achteraf gezien wil je dit juist gelijk ook in deze functie kunnen doen.

### Stap 2: Fetch

De fetch function heeft een query nodig als argument en een format waarin je het terug wilt krijgen is optioneel.
Stel voor dat je alleen een fetch wilt doen naar een URL waarvan ik dacht dat dat nodig was bij het fetchen van mijn gist, dan hoef je wellicht niet ook een format mee te geven.
Maar als je het wel in ```=json``` terug wilt, kun je dit format opgeven als tweede argument.

In de functie zelf staat dan een ternary operator die kortom zegt "Oké, als er een format is opgegeven, moet je dat format achter de url plakken en anders fetch je puur alleen de opgegeven query.

```javascript

function fetchData( query, format){
    // Format is JSON by default unless otherwise stated
    return format ? fetch(`${ query }&format=${ format }`) : fetch(`${ query }`);
}

```


### Stap 3: Dataresponse
Om de fetch af te handelen en kun je dataresponse gebruiken. Deze functie is async omdat ik de fetch wil awaiten in de functie. De functie neemt als argument een fetch (fetch promise). Hij await netjes de data en returnt dan de data.

Naar mijn mening, als ik er niet naast zit, heb ik nu ook een higher-order function gemaakt. Een tweede argument is namelijk optioneel en als tweede argument kun je een functie meegeven. Die functie wordt dan uitgevoerd met de response erin.

### Stap 4: toJSON

## Opschonen van data uit de survey
Ik heb gekozen voor de kolom "welke talen spreek je?". Sommige mensen hadden niets op geschreven, sommige schreven één taal op, sommige mensen schreven meerdere talen op en daaronder vallen mensen die het puntkomma, komma en bijvoorbeeld spatie gescheiden waarden opschrijven. Ook heb je dan nog mensen die de talen gewoon lowercase hebben ingevoerd.

Best wel vuil dus, daarom zag ik het al



In delen, eerst fuction calls in function calls



- Daarna ook semi- higher-order-functions

- Daarna wilde ik gaan chainen, maar ik wist niet zo goed hoe, na het college over asynchronous had ik weer even een refresher over Promises gehad, begrijp het nu nog beter en weet ondertussen ook hoe je custom errors kunt maken.

- Ejob deelde zijn manier van chainen met mij en toen heb ik alles omgetovert naar functions die promises returnen waardoor je erop door kunt chainen. Dat maakt het ook gelijk veel leesbaarder.


**De beschikbaarheid van functies**
Laurens legde uit dat als je een overkoepelende functie gebruikt die verschillende functies afhandelt
Laurens explained that if you use only one function to handle the functions listed above,
    you don't need to import them all. You only need the import the function that handles and awaits all
    the functions because that function can acces the functions when defined in the same script.

    But! That wasn't entirely my intention to begin with and not entirely functional in my opinion. Because right know, 
    you can only use the outer function which uses all the inner functions in a very specific way for a specific usecase, while you
    maybe only want to fetch something (and in a different format). Or only want to clean data.

    That's why I export them all anyway, so I can import them one by one if I need them anyway.


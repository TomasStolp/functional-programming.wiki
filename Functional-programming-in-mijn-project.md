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
Om de fetch af te handelen en kun je dataresponse gebruiken. Deze functie is async omdat ik de fetch wil awaiten in de functie. De functie neemt als argument een fetch (fetch promise). Hij await netjes de data en returnt dan de data. Dit is een higher order function omdat je een optionele "callback" functie kunt meegeven als argument.

```javascript

async function dataResponse( fetch, fn ){

    // Await the given fetch promise 
    let response = await fetch;
    let result = fn ? await fn(response) : response;
    
    // if callback function is given use it, call it, else just return the response
    return result;
}

```

Eerst wordt de await op de fetch gebind aan de response. Ik kan await gebruiken omdat ik een async function heb gemaakt door het 
keyword async voor de functie te schrijven. Dit is niets meer dan syntactical sugar om de structuur iets leesbaarder te maken en niet met bij wijze van spreken 10 keer ```javascript .then() ``` te gebruiken.

Daarna bind ik een expressie aan de variabele result. Daarin staat een ternary operator. Dat is eigenlijk gewoon een kortgeschreven if statement. Op het moment dat hetgeen aan de linkerkant van de operator evalueert naar true, dan wordt de eerste waarde na het vraagteken teruggestuurd. Als het evalueert naar false zal de tweede waarde worden teruggestuurd en worden gebind aan de variabele result. In dit geval wil ik weten of 'fn' (de optionele functie) is meegegeven. Zo ja, dan geef ik die functie de response mee van de fetch en await ik die. Zo niet, dan wordt de response teruggestuurd.

Naar mijn mening, als ik er niet naast zit, heb ik nu ook een higher-order function gemaakt. Een tweede argument is namelijk optioneel en als tweede argument kun je een functie meegeven. Die functie wordt dan uitgevoerd met de response erin.

### Stap 4: toJSON
Vervolgens kun je de functie toJSON aanroepen als je dat wilt. "Als je dat wilt" zie ik als iets moois. In dit geval wil ik dat natuurlijk, maar als een andere developer graag deze stap overslaat, kan dat natuurlijk omdat alle stappen allemaal in vrij "pure" functies staan.

```javascript
async function toJSON( response ){
    let jsonData = await response;
    let res = await jsonData.json();

    return res;
}
```

## Functions calls in function calls (toeneembare leesbaarheid)

Ik **begon** met het in elkaar zetten van de **meest slecht leesbare function calls** zoals hieronder te zien is.
Ik was hier een beetje de draad kwijt en wist dat dit niet de manier was, maar hoe ik mijn functies kon chainen was mij weer even een raadsel. 

```javascript

async function fetchAndconvert(url, query){
    let result = await dataResponse( 
        fetchData( createQuery(url, query), 'json' ), toJSON
    );
    return result;
}

```
Dus ik roep hier functies aan die in een losse module staan. Maar de manier waarop ik call is uitermate slecht leesbaar en niet de manier.

Toen liet Eyob zien hoe hij Promises returned en na een recap op Promises van Laurens had ik het weer in de vingers. Ook begrijp ik nu nog beter hoe je custom errors kunt maken.

Toen heb ik alle functies in mijn module omgetovert tot asynchronous code. In mijn module staat één overkoepelende functie die al mijn functies aanroept. Die hoeft in mijn usecase alleen maar beschikbaar te zijn in het script waarin ik het import.

Eerst had ik alle functies geimporteerd in mijn script.js. Maar dat is volgens Laurens helemaal niet nodig. 
Laurens legde uit dat als je een overkoepelende functie gebruikt die verschillende functies afhandelt die in hetzelfde script staan, je alleen die overkoepelende functie hoeft te importen in een script waar jij het wilt gebruiken. Dan doet die functie nog steeds wat het moet doen omdat die wel in de module toegang heeft tot de andere functies in hetzelfde script.

Dat heb ik uiteindelijk gedaan omdat ik die overkoepelende functie alleen gebruik ik mijn usecase op dit moment. De functies die worden aangeroepen zijn overigens juist heel puur. Maar, dit was niet helemaal mijn intentie en het idee is niet helemaal functional, want als je nu alleen de outer function import kun je ook daadwerkelijk maar één ding en krijg je één soort output als je de juiste data erin stopt. Stel voor dat iemand anders alleen maar iets wilt fetchen, dan kan het niet met de outer function.

Daarom heb ik alle gebruikte functies in de outer function wel geëxporteerd. Zodat je deze losse functies ook kunt importeren als het nodig is.

```javascript

async function getData(url, query){
    const newQuery = createQuery(url, query);
    const fetch = await fetchData(newQuery, 'json');
    const data = await dataResponse(fetch, toJSON);
    
    return data;
}

```

```javascript
getData(url, query).then(data =>{
    console.log(data)
}) 
```

**Nogmaals: als je dus zelf de losse functies wilt gebruiken kun je die importen en deze functies zelf inzetten.**

## Opschonen van data uit de survey
Ik heb gekozen voor de kolom "welke talen spreek je?". Sommige mensen hadden niets op geschreven, sommige schreven één taal op, sommige mensen schreven meerdere talen op en daaronder vallen mensen die het puntkomma, komma en bijvoorbeeld spatie gescheiden waarden opschrijven. Ook heb je dan nog mensen die de talen gewoon lowercase hebben ingevoerd.

Best wel vuil dus. Ik begon eerst met oplossen van mijn eigen specifieke usecase. Dus alle lege waardes, alle puntkomma's en spaties eruit vissen.

### Stap 1. From column to array

De onderstaande functie doet het volgende. Ik wil graag een kolom ontvangen in de vorm van een string. De waarden moeten newline gescheiden zijn.

Dan return ik een gelijk een promise. Als de opgegeven data undefined is reject ik de promise en maak ik een custom error die op te vangen is met ```javascript .catch(err => console.log(err))```.
```javascript

function columnToArray (column) {
    return new Promise((resolve, reject) =>{
        if(column !== undefined){ 
            resolve(column.split(/\n/g));
        }else{
            reject( new Error("Given data is undefined") )
        }
    })
}

```

### Stap 2. Filter out empty values
Bij deze functie filter ik alle lege values eruit.

```javascript
function filterEmptyValues(data){
    return new Promise((resolve, reject)=>{
        if(data !== undefined){       
            resolve(data.filter(item => item !== "" ))
        }else{
            reject(new Error('data is undefined'))
        }
    })
}
```

### Stap 3. Replace and seperate values
Deze functie heeft wat meer toelichting nodig. De data parameter wilt een array van values krijgen. Dan een regular expression die je er zelf aan mee moet geven en een optionele newValue wat de vervanger wordt voor het opgegeven patroon in de regexp. Op het moment dat je de newValue niet meegeeft is de default newValue een ',' komma. 

Het niet functionele hieraan is dat ik waardes nog tijdelijk opsla in variabelen.
Eerst had ik alle stappen gechained en genest. Maar dat werd onleesbaar dus daarom ging ik multiline werken zodat de leesbaarheid beter werd, alleen kun je niet iets multiline resolven. Daarom sla ik de uitkomst eerst op in een variabele zodat ik die kan resolven.

Eerst haal ik alle spaties eruit die ik vervang met geen spaties.
Dan gebruik ik de opgegeven regexp om in mijn geval puntkomma's, komma's etc. te kunnen vervangen met een komma. 
Vervolgens split ik op dezelfde waarde zodat ik een array van arrays met alle talen.

```javascript

function replaceAndSeperate(data, regexp, newValue = ','){
   
    return new Promise((resolve, reject) => {

        if(data !== undefined){
            console.log(data)
            let noSpace = data.map(entry => entry.replace(/[ ]/g, ""))
            console.log(noSpace)

            let transformedData = noSpace.map(entry => {
                return entry.replace(regexp, newValue).split(newValue)
            });

            resolve( transformedData );
        }else{
            reject(new Error('Given value is undefined'))
        }
    })
    
}
```

### Stap 4. Capatalizen alle waarden
In de laatste stap kun je alle waarden capatalizen als je dat zou willen. De functie wilt een array, zorgt er dan voor dat elke value in de array eerst in zijn geheel naar lowercase wordt omgezet en vervolgens pak ik de eerste character en die replace ik voor dezelfde character maar dan .toLowerCase().
```javascript
function capatalize(arrays){
    return new Promise((resolve, reject)=>{
        if(arrays !== undefined){

            let newData = arrays.map((array) => {
                return array.map((item) => {
                    return item.replace(item.charAt(0), item.charAt(0).toUpperCase() ) 
                }) 
            })

            resolve(newData)
        }else{
            reject(new Error('Value is undefined, need an array'))
        }
    })
}
```


### Then 
Eerst was ik erachter na Eyob zijn voorbeeld gezien te hebben dat ik de functions kon chainen met ```javascript .then()``` zoals hieronder:

```javascript

const talenData = columnToArray(testData)
    .then(data => filterEmptyValues(data) )
    .then(data => replaceAndSeperate(data, /[, ;]+/g, ',') )
    .then(data => capatalize(data))
    .then((data) => data.map(item => {
        return { 
            talen: item 
        }
    }))
    .then(data => console.log(data))
    .catch(err => console.log(err));

```

### Async & Await
Daarna vertelde Laurens dat ik nog async await kon gebruiken. Dit heb ik uiteindelijk gedaan. Maar met een niet goed genoeg begrip wat de async function per definitie zelf teruggeeft. Die returned namelijk niet de uiteindelijke waarde, maar ook een promise. Toen begreep ik pas dat je alsnog één ```javascript .then() ``` moet inzetten om de uiteindelijke data af te handelen. Dat doe ik hieronder: 

```javascript

 const talenData = async (data) => {
        let colums = await columnToArray(data)
        let noEmptyValues = await filterEmptyValues(colums)
        let cleanedData = await replaceAndSeperate(noEmptyValues, /[,;]+/g, ',')
        let capatalized = await capatalize(cleanedData)
        let newData = await capatalized

        console.log(newData)
        return newData;
    }

talenData(testData).then(data => {
    console.log(data)
}).catch(err => console.log(err));

```



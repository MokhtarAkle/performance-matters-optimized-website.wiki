Zoals in de analyseerfase is aangegeven heb ik eerder data gefilterd, namelijk client side voor CtC en met behulp van url parameters voor de squad page, voorbeelden hiervan zijn te vinden op de pagina van de analyseer fase. Ik wist dus al dat de parameter manier niet zou werken en ik dus gebruik zou moeten maken van de `filter()` methode om de data te filteren. Wel kon dit nu server side omdat de data van een API wordt gehaald en de elementen op de site gerendered worden volgens deze data. Ik ben dus als eerste gaan kijken naar de mdn pagina voor de filter functie om een refresher te krijgen van de nodige elementen om dit te laten werken.

MDN pagina: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter

Ik wist uit eerdere ervaring dat de fetchJson functie de data ophaalde en met res.render werd de data meegegeven aan de pagina om hier wat mee te doen. Het idee was dus dat ik een filter zou toepassen op de data die met de render werd meegegeven. Nadat ik het filter probeerde toe te passen kreeg ik uiteraard meteen een error. Deze gaf aan dat filter geen functie was, een teken dat het verkeerde bestandstype wordt gebruikt. Door gebruik te maken van `console.log(typeof ...)` te gebruiken kwam ik erachter dat het data bestand inderdaad een object was en geen array. Een filter kan namelijk alleen toegepast worden op een array.

### Van object naar array

Mijn volgende doel was dus het veranderen van het object naar een bruikbaar array. Na hier wat na te googlen realiseerde ik me dat er een paar manieren waren om dit te doen. Ik probeerde eerst gebruik te maken van Object.entries i.c.m code gevonden op het internet, dit werkte helaas niet meteen:  
``` res.render('index', Object.fromEntries(Object.entries(data).filter(([word]) => word.town == "Amsterdam"))); ```
Na een console.log uit te voeren realiseerde ik me dat Object.entries een key, value pair teruggaf terwijl ik in dit geval alleen de values nodig had. Gelukkig bestaat Object.values ook, een functie die me de data gaf zoals terug te vinden is de API. Ik dacht dat ik hier op kon filteren maar het bleek dat ik nog niet helemaal in de goede plaats zat. Object.values gaf namelijk een object terug met daarin de array smartzones. Door gebruik te maken van data.smartzones kreeg ik de correcte array terug.

Bronnen: https://masteringjs.io/tutorials/fundamentals/filter-object https://stackoverflow.com/questions/5072136/javascript-filter-for-objects

### Filters en modules

Omdat ik nu de correcte array terug kreeg, kon ik beginnen met de filter functie toe passen in combinatie met queries. Ik had nog een filter er in staan van mijn client side implementatie van het filter, deze kon ik gebruiken nadat ik de name en wat waardes had veranderd. Vervolgens was het een kwestie van vergelijken tussen de gegeven queries en de gegeven data. Hier heb ik gebruik gemaakt van .includes om te checken of de opgehaalde data dezelfde string heeft als de gegeven query. Omdat size een int is en geen string moest ik hier gebruik maken van == om de waardes gelijk te stellen. 

### Uiteindelijk implementatie filter
```
    if(req.query){
        filtered = Object.values(data.smartzones).filter(value => {
          return (value.town.includes(req.query.town) && value.utilization.includes(req.query.utilization) && value.size == req.query.size) 
          || (value.town.includes(req.query.town) && value.utilization.includes(req.query.utilization)) 
          || value.town.includes(req.query.town) 
          || value.utilization.includes(req.query.utilization) 
          || value.size == req.query.size
        })
```

Ik probeerde er voor te zorgen dat je de filters kon combineren door gebruik te maken van de && en || operators maar dit werkte helaas niet. Wel dacht ik dat het een goed idee zou zijn om deze code als een module op te slaan zodat het makkelijk gebruikt zou kunnen worden door teamleden. Tijdens onderzoek hiernaar realiseerde ik me hoe makkelijk het was om een module op NPM te uploaden, wat ik hierna begon te doen. 

Gebruikte guide: https://www.makeuseof.com/npm-publish-package-how/

Na de module te publishen realiseerde ik me dat de verkeerde data werd meegegeven waarna ik terug ben gegaan om de module te updaten. Na wat rond te spelen met de plaatsing van functies en een toevoeging van een return en functie parameters, gaf de module mij correct het gefilterde data bestond terug. In de toekomst wil ik hier nog een uitgebreide readme toevoegen om het makkelijker te maken voor teammates om deze te gebruiken.

### Module code en gebruik
```
module.exports = function filterSzones(req, data){
    let filtered;
        
    if(req.query){
        filtered = Object.values(data.smartzones).filter(value => {
          return (value.town.includes(req.query.town) && value.utilization.includes(req.query.utilization) && value.size == req.query.size) 
          || (value.town.includes(req.query.town) && value.utilization.includes(req.query.utilization)) 
          || value.town.includes(req.query.town) 
          || value.utilization.includes(req.query.utilization) 
          || value.size == req.query.size
        })
      return filtered;
  }
  }

res.render('index', {smartzones: filters(req, data)});
```

### Toevoeging Progressive enhancement

Om meer in de gewoonte komen van progressive enhancement gebruiken, probeerde ik het toe te passen op de nieuwe filter functie. Na hier wat meer onderzoek over te doen, realiseerde ik me dat ik de oplossing eigenlijk al had ingebouwd maar andersom. Namelijk een if statement in javascript waarmee ik de classlist verander als deze een bepaalde class heeft. Het originele filter element was automatisch verstopt en maakte gebruik van JS om dit te weergeven, door dit simpelweg om te draaien is het element met progressive enhancement gebouwd. Wat er nu namelijk gebeurt als je geen JS actief hebt is dat het hele filter wordt weergeven met volledige functionaliteit aangezien het verder alleen HTML is.

### Site met JS uit

![image](https://github.com/MokhtarAkle/performance-matters-optimized-website/assets/45001009/876cb8de-6d1b-411a-9c5f-b9157af7d38d)

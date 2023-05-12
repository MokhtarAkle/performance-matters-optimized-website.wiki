Tijdens deze sprint gaan we werken aan de user story omtrent filteren en sorteren. We zullen hierbij verder werken aan de Git van Mokhtar. We zullen hiervoor doormiddel van server en client side scripting wijzigingen moeten verichten om het werkend te krijgen.

Hieronder is onze miro board te zien en onze team canvas. Op het projectboard kan je onze voortgang volgen.

# Team canvas

Om onze samenwerking te verbeteren en duidelijke afspraken en verwachtingen te hebben, zijn we een team canvas gaan maken. We zijn hier eerst onze eigen verwachtingen en doelen gaan invullen waarna we samen gingen bespreken wat ve van elkaar verwachten tijdens de samenwerking. Ook hebben we onze eigen skills op een rijtje gezet om een goed beeld te krijgen van elkaars vaardigheden en wat voor werk we van elkaar konden verwachten. Deze onderdelen hebben we samen gedocumenteerd op het gegeven template in een eigen miro bord.

# Miro bord team canvas: https://miro.com/app/board/uXjVMSIV9h8=/


![image](https://user-images.githubusercontent.com/45001009/232488020-eb6adc9a-f8b8-4bea-86e3-ba4de8ad21d4.png)


# Verkenning bestaande filter systemen

In het verleden heb ik al meerdere filter systemen gemaakt waarin ik client-side en server side data heb afgehandelt maar het leek erop dat het deze keer niet op die manieren zou lukken. Nadat ik naar de API parameters keek, realiseerde ik me namelijk dat er alleen sorteer parameters bestonden en geen filter parameters. Dit betekent dat ik het filter niet kon opbouwen via queries en een custom link zoals ik bij connect your squad page had gedaan en het is ook niet realistisch om dit client-side af te handelen omdat we proberen te leren om server-side dingen af te handelen. Wel wist ik dat de filter functie mijn beste optie zou zijn omdat we met arrays aan data werken. Ik zou er later achter komen dat de data als een object opgehaald zou worden wat een probleem zou worden in de toekomst.
  
### Afhandeling filter connect-your-tribe-squad-page
```
app.get('/', (req, res) => {

  let slug = req.query.squad || 'squat-c-2022'
  let orderBy = req.query.orderBy || 'name'
  let direction
  let role = req.query.role

let squadUrl = url + slug + '?orderBy=' + orderBy + '&direction=' + direction + "&role=" + role

  fetchJson(squadUrl).then((data) => {
    res.render('index', data)
  })
})

```

### Afhandeling client-side CtC filter

```
function filterTest(){
  
  for (let i = 0; i < checkboxes.length; i++){
    checkboxes[i].addEventListener("change", () =>{
      if(checkboxes[i].name == "filterLoc" && checkboxes[i].checked){
        let locCheck = smartzones.filter(location => location.town == checkboxes[i].value);
        depopulate();
        populate(locCheck);
        depopDynamic();
        dynamicFill[i].textContent = checkboxes[i].value;
        dynamicFill[i].style.display = "inline";
      }
      else if(checkboxes[i].name == "filterFunc" && checkboxes[i].checked){
        let funcCheck = smartzones.filter(functionality => functionality.function == checkboxes[i].value);
        console.log(checkboxes[i].value)
        depopulate();
        populate(funcCheck);
        depopDynamic();
        dynamicFill[i].textContent = checkboxes[i].value;
        dynamicFill[i].style.display = "inline";
      }
      else if(checkboxes[i].name == "filterGrootte" && checkboxes[i].checked){
        let sizeCheck = smartzones.filter(area => area.size == checkboxes[i].value);
        depopulate();
        populate(sizeCheck);
        depopDynamic();
        dynamicFill[i].textContent = checkboxes[i].value;
        dynamicFill[i].style.display = "inline";
      }
      else if(checkboxes[i].name == "filterGebruik" && checkboxes[i].checked){
        let usageCheck = smartzones.filter(usage => parseInt(usage.utilization) < parseInt(checkboxes[i].value));
        depopulate();
        populate(usageCheck);
        depopDynamic();
        dynamicFill[i].textContent = checkboxes[i].value;
        dynamicFill[i].style.display = "inline";
      }
      else{
        depopulate();
        populate(smartzones);
        depopDynamic();
      }
    });
  }
  }
  filterTest();
}
```


### Sorteer 
Voor het sorteren hoefen we niet al te veel te veranderen. Tijdens de vorige sprint was er al het basis gezet namelijk. Ik moet tijdens deze sprint der voor zorgen dat het er via de API afhandelingen worden gedaan + de knop alleen wat mooier maken.
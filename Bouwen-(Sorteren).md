Voor het sorteer functie heb ik gebruik gemaakt van principes en conventies die ik in voorgaande sprints had geleerd. De soorteer knop was er al maar niet werkend dus wat ik heb gedaan is een aanpassing maken in NodeJS doc. Zoals te zien is in de onderstaande wordt er alle smartzones opgehaald en dan een orderby functie gegeven wat werkt op het moment dat je klikt op sorteren op naam.

```
 <a href="/?orderBy=name&direction=ASC'" button class="sortSize">naam</button>
```


```
router.get('/', function(req, res, next) {
  const { query } = req
  console.log(query.orderBy);
  let orderBy = req.query.orderBy || 'publishedAt'
  let smartUrl = url + '?orderBy=' + orderBy + '&direction=ASC' 

  fetchJson(smartUrl).then((data) => {
    console.log(smartUrl)
    res.render('index', data)
  })
});

```
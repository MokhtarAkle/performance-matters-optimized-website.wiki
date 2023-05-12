# Branches en pull requests

We hebben allebei in verschillende branches gewerkt, namelijk Mokhtar in de main en Fatih in de FatihAMCA branch. We zijn in aparte branches gaan werken omdat we allebei in dezelfde bestanden aan dezelfde code zouden werken op momenten en code conflicten wilden vermijden. Om onze code samen te voegen voor het eindproduct, hebben we gebruik gemaakt van pull requests. Met een pull request vraagt een collaborator aan een mede collaborator of de code samengevoegd kan worden tot 1 geheel, dit zorgt er vaak voor dat je merge conflicts krijgt. Een merge conflict krijg je als de code van de twee branches overlapt. In zo'n geval is het de bedoeling dat de persoon die de pull request behandelt, dit conflict oplost door 1 van de 2 versies te selecteren of handmatig een combinatie van de twee te maken.


### Merge requests log 
![image](https://github.com/MokhtarAkle/performance-matters-optimized-website/assets/45001009/716d6d1e-8c91-4cab-9e87-5dc886d8817c)
  
Zoals te zien is in bovenstaande screenshot, is de merge niet heel soepel verlopen (zoals verwacht). Na de eerste merge realiseerde we dat er nog een deel miste op Fatih's branch, dit werd snel aangevuld. Nadat we de vernieuwde versie probeerden te mergen realiseerde we ons dat er een heel deel van het bestand miste aangezien het ergens in het conflict was verwijderd. Dit zorgde ervoor dat we alle voorstaande veranderingen moesten terugzetten waarna we opnieuw de merge moesten doen met de nieuwe code, zonder deze keer de bestaande code te verwijderen. Na nog wat kleine veranderingen aan beide branches, is er 1 final merge gedaan waarna alles lokaal goed werkte. 

# Integratie Cyclic

De integratie is weer door cyclic gedaan. Meestal is dit een 1 knop proces maar omdat er gebruik gemaakt wordt van een ENV bestand moesten de waardes hierin er handmatig toegevoegd worden. Na dit gedaan te hebben bleek er nog een fout te zijn in de package-lock waardoor cyclic niet wou opstarten. Na door mijn recente veranderingen te gaan realiseerde ik mij dat er een ] en , verkeerd geplaats waren. Na deze in de correcte plaats te zetten werkte Cyclic ook en was de integratie compleet.
  
### Commits:
![image](https://github.com/MokhtarAkle/performance-matters-optimized-website/assets/112856020/24a367c6-e25f-41b2-869e-c1d29fb60724)
![image](https://github.com/MokhtarAkle/performance-matters-optimized-website/assets/112856020/59d88f8a-6a49-424b-b4f1-8a4b4afa3ff3)


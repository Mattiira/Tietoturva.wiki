# Toimialueen ryhmäkäytäntö (Default Domain Policy)

Toimialuetta koskevaan ryhmäkäytäntöön tehtiin seuraavat muutokset:

* Tili lukittuu kolmesta virheellisestä salasanasta
* Lukitus voidaan avata vain järjestelmänvalvojan toimesta
* Virheellisten salasanojen laskuri nollaantuu 24 tunnissa
* Pakotettu uloskirjaus sallittujen kirjautumisaikojen ulkopuolella

## Skripti ryhmäkäytäntöjen dokumentointiin

Ryhmäkäytännöt voi dokumentoida skriptin `GPORaportti.ps1` avulla.
```Powershell
# Skripti, joka tuottaa html-pohjaisen raportin ryhmäkäytännöistä

# Kysytään käyttäjätlä tiedoston nimi ja polku

$Tiedosto = Read-Host -Prompt "Anna tiedoston polku ja nimi"

#Luodaan kaikki GPO:t sisältävä HTML-raportti ja tallennetaan se
Get-GPOReport -All -ReportType Html -Path $Tiedosto
```

## Ryhmäkäytäntöraportti

viimeisin [raportti](https://github.com/Mattiira/Tietoturva/blob/master/GPO-raportti.html) löytyy code-sivulta
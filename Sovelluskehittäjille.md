# Sovelluksen vaatimat kirjastot ja moduulit

Sovellus käyttää Qt:n työkaluja käyttöliitymän muodostamiseen. Ne asennetaan komenolla: `pip install PySide6`.

Tietokantayhteyksien muodostamiseen ja transaktioihin käytetään Psycopg- kisrjastoa, joka asennetaan komenolla: `pip install psycopg2`

Sovelluksen vaatimat kirjastot voidaan myös asentaa `requirements.txt`-tiedoston avulla komenolla `pip install -r requirements.txt`. `requirements.txt` tiedosto luodaan komenolla: `pip freeze > requirements.txt`

Tiedosto näyttää seuraavalta:

```
psycopg2==2.9.10
PySide6==6.9.0
PySide6_Addons==6.9.0
PySide6_Essentials==6.9.0
shiboken6==6.9.0
```

Sovellus käyttää TiVi20Oa:n aiemmin luomia moduuleja. Ne ilmenevät seuraavatsa taulukosta:

| Moduuli | Käyttötarkoitus |
|---|---|
`dbOperations.py` | Tiedokantaobjektien käsittely
`uiTemplate.py` | Mallinne pääohjelmalle

## Sovelluksen kirjastot, moduulit ja tiedostot

Sovellus koostuu seuraavista tiedostoista ja hakemistoista:

| Hakemisto tai tiedosto | Käyttötarkoitus |
|---|---|
`exportTool.py` | Varsinainen sovellus
`exportTool.ui` | Sovelluksen käyttöliittymän qml-pohjainen käyttöliittymä
`exportTool_ui.py` | Käyttöliittymä python-kielellä

## Sovelluksen käyttämät kyselyt

Sovellus hakee tietokannan `informatio_schema`-nimiavaruudesta tietoja tietokantaan kuuluvasta objekteista. Tietokannan taulut ja näkymät on listattu järjestelmätauluun `tables`.

Käyttäjätaulut (user tables) ja -näkymät(user views) saadaan selville seuraavalla kyselyllä:

```SQL
SELECT table_name, table_type
	FROM information_schema.tables
		WHERE table_schema NOT IN ('information_schema', 'pg_catalog');
```

Järjestelmätaulut (system tables) ja -näkymät sijaitsevat `information_schema` ja `pg_catalog` nimiavaruuksissa eli skeemoissa. Ne on rajattu kyselyn ulkopuolelle alikyselyllä NOT IN Tietokannassa olevien käyttäjätaulujen ja -näkymien tyypit saadaan selvitettyä seuraavalla kyselyllä:

```SQL
SELECT DISTINCT table_type
	FROM information_schema.tables
		WHERE table_schema NOT IN ('information_schema', 'pg_catalog');
```

`DISTINCT`-määre näyttää arvon vain kerran.
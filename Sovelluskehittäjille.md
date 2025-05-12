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
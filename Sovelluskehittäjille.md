# Sovelluksen vaatimat kirjastot ja moduulit

Sovellus käyttää Qt:n työkaluja käyttöliitymän muodostamiseen. Ne asennetaan komenolla: `pip install PySide6`.

Tietokantayhteyksien muodostamiseen ja transaktioihin käytetään Psycopg- kisrjastoa, joka asennetaan komenolla: `pip install psycopg2`

Sovellus käyttää TiVi20Oa:n aiemmin luomia moduuleja. Ne ilmenevät seuraavatsa taulukosta:

| Moduuli | Käyttötarkoitus |
|---|---|
`dbOperations.py` | Tiedokantaobjektien käsittely
`uiTemplate.py` | Mallinne pääohjelmalle
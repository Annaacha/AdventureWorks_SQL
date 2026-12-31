# Försäljningsuppföljning på AdventureWorks

Individuell inlämningsuppgift – SQL

**Författare:** Anna Chaichok  
**Utbildning:** Data Scientist  
**Kurs:** SQL  
**Databas:** AdventureWorks2025  
**Inlämningsdatum:** 2027-01-03  

## 1. Projektbeskrivning och syfte

Projektet syftar till att analysera den registrerade försäljningen i företaget AdventureWorks med hjälp av SQL och Python.

SQL används för att hämta, kombinera, gruppera och sammanfatta information direkt från databasen. Python används för att bearbeta, kvalitetssäkra och visualisera analysresultaten i Jupyter Notebook.

Analysen ska bidra till en bättre förståelse för företagets försäljningsutveckling, produktkategorier och regionala försäljningsprestationer.

## 2. Frågeställningar

Projektet besvarar följande frågeställningar:

- Vilka produktkategorier har störst respektive minst försäljningsbelopp?
- Hur varierar försäljningen mellan olika månader?
- Hur fördelas försäljningen mellan olika regioner?
- Har regionen med högst försäljning också flest kunder?

## 3. Databas och analysunderlag

Analysen utgår från relationsdatabasen AdventureWorks2025.

Följande tabeller används:

| Tabell | Innehåll |
|---|---|
| Sales.SalesOrderDetail | Orderrader och försäljningsbelopp |
| Sales.SalesOrderHeader | Orderdatum, kunder och regioner |
| Production.Product | Produktuppgifter |
| Production.ProductSubcategory | Produktunderkategorier |
| Production.ProductCategory | Produkternas huvudkategorier |
| Sales.SalesTerritory | Försäljningsregioner |

Analysen omfattar perioden 30 maj 2022 till 29 juni 2025.

Försäljningsbeloppet beräknas genom att summera kolumnen `LineTotal`, vilket tar hänsyn till antal, styckpris och rabatt. Skatt och frakt ingår inte.

## 4. Teknik och verktyg

- Microsoft SQL Server
- AdventureWorks2025
- SQL
- Python
- Jupyter Notebook
- Visual Studio Code
- Pandas
- Matplotlib
- SQLAlchemy
- PyODBC
- GitHub

### SQL-metoder

I projektet används bland annat:

- SELECT
- INNER JOIN
- LEFT JOIN
- WHERE
- GROUP BY
- ORDER BY
- SUM()
- COUNT()
- COUNT(DISTINCT)
- MIN() och MAX()
- YEAR() och MONTH()

## 5. Projektstruktur

```text
AdventureWorks_SQL/
├── AdventureWorks_Analys.ipynb
└── README.md
```

| Fil | Beskrivning |
|---|---|
| [AdventureWorks_Analys.ipynb](AdventureWorks_Analys.ipynb) | Fullständig analys med SQL-frågor, Python-kod, tabeller, diagram, kvalitetssäkring och slutsatser |
| [README.md](README.md) | Projektbeskrivning, instruktioner och sammanfattning av analysresultaten |

## 6. Installation och körning

### Förutsättningar

För att kunna köra projektet krävs:

- Python
- Jupyter Notebook eller Visual Studio Code med Jupyter-tillägg
- Microsoft SQL Server
- Databasen AdventureWorks2025
- ODBC Driver 18 for SQL Server

### Installation av Python-bibliotek

Installera nödvändiga bibliotek genom att köra följande kommando i terminalen:

```bash
pip install pandas matplotlib sqlalchemy pyodbc jupyter jinja2
```

### Körning av analysen

1. Klona eller ladda ner projektet från GitHub.
2. Säkerställ att SQL Server är tillgänglig och att AdventureWorks2025 är installerad.
3. Öppna `AdventureWorks_Analys.ipynb` i Visual Studio Code eller Jupyter Notebook.
4. Anpassa anslutningsuppgifterna i avsnitt 3 – Anslutning till SQL Server.
5. Välj Windows-autentisering eller SQL-autentisering beroende på din miljö.
6. Kör samtliga kodceller i notebooken med Run All.
7. Granska analysresultaten, tabellerna och diagrammen.

Vid SQL-autentisering anges lösenordet vid körning. Inga lösenord sparas i notebooken eller GitHub-repot.

## 7. Sammanfattning av analysresultaten

### Analys 1 – Försäljning per produktkategori

Bikes har det högsta försäljningsbeloppet och står för cirka 86,2 % av den totala försäljningen. Accessories har det lägsta försäljningsbeloppet.

### Analys 2 – Försäljning per månad

Försäljningen uppvisar en övergripande positiv utveckling under perioden 2022–2024, med variationer mellan olika månader.

Det högsta försäljningsbeloppet registrerades i april 2025 och det lägsta i juni 2025.

### Analys 3 – Försäljning och kunder per region

Southwest har både det högsta försäljningsbeloppet och det högsta antalet unika kunder.

Germany har det lägsta försäljningsbeloppet, medan Northeast har minst antal unika kunder.

Analysen visar även att ett högre kundantal inte nödvändigtvis innebär ett högre försäljningsbelopp.

### Centrala nyckeltal

| Nyckeltal | Resultat |
|---|---:|
| Totalt försäljningsbelopp | 109 846 381,40 |
| Totalt antal unika kunder | 19 119 |
| Antal försäljningsregioner | 10 |
| Antal produktkategorier | 4 |
| Produktkategori med högst försäljning | Bikes |
| Region med högst försäljning | Southwest |
| Region med flest unika kunder | Southwest |
| Antal unika kunder i Southwest | 4 565 |

## 8. Kvalitetssäkring

För att kontrollera analysresultatens tillförlitlighet genomförs följande kontroller:

- Jämförelse mellan databasens totala försäljningsbelopp och försäljningsbeloppen från samtliga tre analyser.
- Kontroll av det totala antalet unika kunder.
- Jämförelse mellan databasens unika kunder och summerat kundantal per region.
- Separat SQL-kontroll av kundantalet i regionen Southwest.

Kontrollerna visar att inga avvikelser har identifierats i de jämförda resultaten.

## 9. Indexering och prestanda

Projektet innehåller även en teoretisk genomgång av indexering i SQL Server, inklusive:

- Hur indexering fungerar.
- Clustered och non-clustered index.
- Fördelar och nackdelar med indexering.
- Indexeringens relevans för de genomförda analyserna.
- Betydelsen av datamängd, frågestruktur och befintliga index.

## 10. Avgränsningar

- Analysen omfattar hela den tillgängliga datumperioden i databasen.
- Den första och sista kalendermånaden omfattar inte hela månaden, vilket bör beaktas vid jämförelser.
- Försäljningsbeloppen avser registrerade orderbelopp och inte verifierade betalda intäkter.
- Kundantalet avser unika kunder som har lagt beställningar, inte samtliga registrerade kunder.
- En kund kan i teorin förekomma i flera försäljningsregioner.
- Analysen identifierar variationer och mönster men fastställer inte bakomliggande orsaker.
- Indexering behandlas teoretiskt utan praktisk prestandamätning.

## 11. Slutsats och rekommendationer

Analysen visar att företagets försäljning till stor del är koncentrerad till produktkategorin Bikes och att Southwest är den ledande försäljningsregionen.

Resultaten kan användas som beslutsunderlag för:

- Sortimentsplanering.
- Försäljningsstrategier.
- Marknadsföringsinsatser.
- Lagerhållning och resursplanering.
- Regional kund- och försäljningsuppföljning.

Vidare analyser rekommenderas för att undersöka kundtyper, köpbeteenden, orderstorlek, köpfrekvens och eventuella säsongsvariationer.

## 12. Författare

**Anna Chaichok**  
Data Scientist – Yrkeshögskoleutbildning  
Individuell inlämningsuppgift inom SQL, 2026–2027.

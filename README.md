# Försäljningsuppföljning på AdventureWorks

Individuell inlämningsuppgift i SQL inom utbildningen
Data Scientist på EC Utbildning.

## Syfte

Projektets syfte är att analysera den registrerade
försäljningen i AdventureWorks2025 med hjälp av SQL och Python.

Projektet omfattar:

- Försäljning per produktkategori.
- Försäljning per månad.
- Försäljning och antal unika kunder per region.
- Kontroll och validering av analysresultaten.
- En återanvändbar rapportfunktion för periodjämförelser.

## Projektstruktur

- `sales_analysis.ipynb` – Notebook med kod, analyser,
  diagram, kontroller och tolkningar.
- `requirements.txt` – Pythonpaket och versioner.
- `README.md` – Information och köranvisningar.
- `.gitignore` – Filer som inte ska inkluderas i repot.

## Krav

- Python 3.12
- SQL Server
- AdventureWorks2025
- ODBC Driver 18 for SQL Server
- VS Code med tilläggen Python och Jupyter

Pythonpaket som används:

- pandas
- matplotlib
- sqlalchemy
- pyodbc
- ipykernel

## Installation

Klona repot:

```powershell
git clone https://github.com/rayya89/adventureworks-sales-analysis.git
cd adventureworks-sales-analysis
```

Skapa och aktivera en virtuell miljö:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Installera Pythonpaketen:

```powershell
python -m pip install -r requirements.txt
```

## Databasanslutning

Återställ AdventureWorks2025 i SQL Server med den
backupfil som tillhör kursuppgiften.

Öppna `sales_analysis.ipynb` och anpassa
anslutningsuppgifterna i avsnittet Databasanslutning.

- `server`: Namnet på den lokala SQL Server-instansen.
- `port`: Eventuell port, annars `None`.
- `auth`: `windows` eller `sql`.
- `username`: Användarnamn vid SQL-inloggning.
- `database`: AdventureWorks2025.
- `trust_local_certificate`: Sätts till `True` endast
  för en egen lokal övningsserver med självsignerat certifikat.

Vid SQL-inloggning anges lösenordet dolt när
anslutningscellen körs.

Inga lösenord eller databasbackuper lagras i repot.

## Körning

1. Öppna `sales_analysis.ipynb` i VS Code.
2. Välj den virtuella miljön `.venv` som kernel.
3. Kontrollera databasanslutningen.
4. Kör samtliga celler med Restart & Run All.

Notebooken innehåller hela analysen, inklusive SQL-frågor,
resultattabeller, diagram, kontroller och slutsatser.

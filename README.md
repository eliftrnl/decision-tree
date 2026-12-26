# Decision Tree Management System

[![CI](https://github.com/eliftrnl/decision-tree/actions/workflows/ci.yml/badge.svg)](https://github.com/eliftrnl/decision-tree/actions/workflows/ci.yml)

[Türkçe](README.tr.md)

A full-stack web app to manage the tables, columns and data of decision trees without writing code. Data can be imported and exported as Excel, CSV and JSON.

> Built during my internship at VakıfBank and shared with permission. It is not an official product of the bank. The sample data is made up.

![Data entry](docs/images/data-entry.png)

<details>
<summary>More screenshots</summary>

![Table management](docs/images/tables.png)

![Column management](docs/images/columns.png)

</details>

## Highlights

- **Data-independent design:** tables and columns are defined in the interface. A new decision tree needs no code change.
- **Flexible storage:** rows are stored in MySQL's native `JSON` column type.
- **Smart Excel import:** rows are matched by a unique column. Existing data can be replaced or merged.
- **Conversion:** two-way conversion between Excel and JSON, plus CSV import and export.
- **Validation:** rows are checked against the column rules.

## Architecture

```mermaid
flowchart LR
    A[Angular app] -->|REST| B[ASP.NET Core API]
    B --> C[Excel, JSON, validation and conversion services]
    B --> D[EF Core]
    D --> E[(MySQL)]
```

| Layer | Technology |
|---|---|
| Backend | C#, ASP.NET Core 8, Entity Framework Core 8 |
| Frontend | Angular 21, TypeScript, RxJS |
| Database | MySQL 8 |
| Excel | ClosedXML, EPPlus |
| API docs | Swagger |

## Getting started

You need the .NET 8 SDK, Node.js 22 and MySQL 8.

```bash
git clone https://github.com/eliftrnl/decision-tree.git
cd decision-tree
```

**1. Database**

```sql
CREATE DATABASE decision_tree_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

**2. Backend**

```bash
cd backend/DecisionTree.Api
cp appsettings.Development.example.json appsettings.Development.json   # add your MySQL password
dotnet tool restore
dotnet ef database update
dotnet run --urls http://localhost:5136
```

Swagger: http://localhost:5136/swagger

In development, sample job application data is added automatically.

**3. Frontend** (in a new terminal)

```bash
cd frontend
npm install
npm start
```

App: http://localhost:4200

## API overview

| Resource | Path |
|---|---|
| Decision trees | `/api/decision-trees` |
| Tables | `/api/decision-trees/{dtId}/tables` |
| Columns | `/api/decision-trees/{dtId}/tables/{tableId}/columns` |
| Rows | `/api/decision-trees/{dtId}/data/tables/{tableId}/rows` |
| Excel | `/api/decision-trees/{dtId}/data/import-excel`, `export-excel` |
| CSV | `/api/decision-trees/{dtId}/data/import-csv`, `export-csv` |
| JSON | `/api/decision-trees/{dtId}/data/generate-json`, `parse-json` |

Sample requests: [docs/api-ornekleri.http](docs/api-ornekleri.http)

## License

[MIT](LICENSE)

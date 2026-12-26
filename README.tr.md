# Decision Tree Management System

[English](README.md)

[![CI](https://github.com/eliftrnl/decision-tree/actions/workflows/ci.yml/badge.svg)](https://github.com/eliftrnl/decision-tree/actions/workflows/ci.yml)

Karar ağaçlarının tablo, kolon ve veri yapısını kod yazmadan yönetmeyi sağlayan full-stack web uygulaması. Veriler Excel, CSV ve JSON olarak içe ve dışa aktarılabilir.

> VakıfBank'taki stajım sırasında geliştirdim ve izinle paylaşıyorum. Bankanın resmi ürünü değildir. Örnek veriler uydurmadır.

## Ekran görüntüleri

![Veri girişi](docs/images/data-entry.png)

![Tablo yönetimi](docs/images/tables.png)

![Kolon yönetimi](docs/images/columns.png)

## Öne çıkanlar

- **Veri bağımsız tasarım:** Tablo ve kolonlar arayüzden tanımlanır, yeni bir karar ağacı için kod değişikliği gerekmez.
- **Esnek saklama:** Satır verileri MySQL'in `JSON` kolon tipinde tutulur.
- **Akıllı Excel içe aktarma:** Satırlar benzersiz kolona göre eşleştirilir, mevcut veri değiştirilebilir veya birleştirilebilir.
- **Dönüşüm:** Excel ve JSON arasında iki yönlü dönüşüm, CSV içe ve dışa aktarma.
- **Doğrulama:** Satırlar kolon kurallarına göre kontrol edilir.

## Teknolojiler

| Katman | Teknoloji |
|---|---|
| Backend | C#, ASP.NET Core 8, Entity Framework Core 8 |
| Frontend | Angular 21, TypeScript, RxJS |
| Veritabanı | MySQL 8 |
| Excel | ClosedXML, EPPlus |
| API belgesi | Swagger |

## Ekranlar

1. **Karar ağaçları:** listeleme, filtreleme, ekleme, düzenleme
2. **Tablo yönetimi:** girdi ve çıktı tabloları
3. **Kolon yönetimi:** veri tipi, zorunluluk, sıralama
4. **Veri girişi:** satır düzenleme, içe ve dışa aktarma

## Kurulum

Gerekenler: .NET 8 SDK, Node.js 22, MySQL 8

```bash
git clone https://github.com/eliftrnl/decision-tree.git
cd decision-tree
```

**1. Veritabanı**

```sql
CREATE DATABASE decision_tree_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

**2. Backend**

```bash
cd backend/DecisionTree.Api
cp appsettings.Development.example.json appsettings.Development.json   # MySQL şifreni yaz
dotnet tool restore
dotnet ef database update
dotnet run --urls http://localhost:5136
```

Swagger: http://localhost:5136/swagger

Geliştirme ortamında örnek iş başvurusu verileri otomatik eklenir.

**3. Frontend** (yeni bir terminalde)

```bash
cd frontend
npm install
npm start
```

Uygulama: http://localhost:4200

## API özeti

| Kaynak | Adres |
|---|---|
| Karar ağaçları | `/api/decision-trees` |
| Tablolar | `/api/decision-trees/{dtId}/tables` |
| Kolonlar | `/api/decision-trees/{dtId}/tables/{tableId}/columns` |
| Satırlar | `/api/decision-trees/{dtId}/data/tables/{tableId}/rows` |
| Excel | `/api/decision-trees/{dtId}/data/import-excel`, `export-excel` |
| CSV | `/api/decision-trees/{dtId}/data/import-csv`, `export-csv` |
| JSON | `/api/decision-trees/{dtId}/data/generate-json`, `parse-json` |

Örnek istekler: [docs/api-ornekleri.http](docs/api-ornekleri.http)

## Proje yapısı

```
backend/DecisionTree.Api/
  Controllers/    API uç noktaları
  Services/       Excel, JSON, doğrulama ve dönüşüm mantığı
  Entities/       Veritabanı modelleri
  Migrations/     EF Core migration'ları
frontend/src/app/
  pages/          Dört ekranın bileşenleri
  services/       API servisleri
docs/             Excel içe aktarma belgeleri ve örnek istekler
```

## Lisans

[MIT](LICENSE)

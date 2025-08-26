# Paraşüt API Örnek Request Body'leri

Bu dosya, Paraşüt API'si için kullanabileceğiniz örnek request body'lerini içerir.

## 🔐 Authentication

### Access Token Alma
```http
POST /oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id=YOUR_CLIENT_ID&client_secret=YOUR_CLIENT_SECRET
```

## 👥 Contacts (Kişiler)

### Yeni Kişi Oluşturma
```json
{
  "data": {
    "type": "contacts",
    "attributes": {
      "name": "Ahmet Yılmaz",
      "email": "ahmet@example.com",
      "contact_type": "person",
      "account_type": "customer",
      "tax_office": "Kadıköy",
      "tax_number": "1234567890",
      "phone": "+90 555 123 45 67",
      "address": "Örnek Mahallesi, Örnek Sokak No:1, İstanbul"
    },
    "relationships": {
      "company": {
        "data": {
          "id": "COMPANY_ID",
          "type": "companies"
        }
      }
    }
  }
}
```

### Şirket Oluşturma
```json
{
  "data": {
    "type": "contacts",
    "attributes": {
      "name": "ABC Şirketi A.Ş.",
      "email": "info@abc.com",
      "contact_type": "company",
      "account_type": "customer",
      "tax_office": "Kadıköy",
      "tax_number": "1234567890",
      "phone": "+90 216 123 45 67",
      "address": "Örnek Mahallesi, Örnek Sokak No:1, İstanbul"
    },
    "relationships": {
      "company": {
        "data": {
          "id": "COMPANY_ID",
          "type": "companies"
        }
      }
    }
  }
}
```

## 🧾 Sales Invoices (Satış Faturaları)

### Basit Satış Faturası
```json
{
  "data": {
    "type": "sales_invoices",
    "attributes": {
      "item_type": "invoice",
      "description": "Web sitesi geliştirme hizmeti",
      "issue_date": "2024-01-15",
      "due_date": "2024-02-15",
      "currency": "TRY",
      "exchange_rate": 1,
      "withholding_rate": 0,
      "vat_withholding_rate": 0,
      "invoice_series": "A",
      "invoice_id": 1,
      "archived": false
    },
    "relationships": {
      "company": {
        "data": {
          "id": "COMPANY_ID",
          "type": "companies"
        }
      },
      "contact": {
        "data": {
          "id": "CONTACT_ID",
          "type": "contacts"
        }
      },
      "details": {
        "data": [
          {
            "type": "sales_invoice_details",
            "attributes": {
              "quantity": 1,
              "unit_price": 5000,
              "vat_rate": 18,
              "description": "Web sitesi tasarım ve geliştirme"
            }
          }
        ]
      }
    }
  }
}
```

### Detaylı Satış Faturası
```json
{
  "data": {
    "type": "sales_invoices",
    "attributes": {
      "item_type": "invoice",
      "description": "Yazılım geliştirme projesi",
      "issue_date": "2024-01-15",
      "due_date": "2024-02-15",
      "currency": "TRY",
      "exchange_rate": 1,
      "withholding_rate": 20,
      "vat_withholding_rate": 0,
      "invoice_series": "B",
      "invoice_id": 2,
      "archived": false,
      "notes": "Proje teslim tarihi: 2024-02-01"
    },
    "relationships": {
      "company": {
        "data": {
          "id": "COMPANY_ID",
          "type": "companies"
        }
      },
      "contact": {
        "data": {
          "id": "CONTACT_ID",
          "type": "contacts"
        }
      },
      "details": {
        "data": [
          {
            "type": "sales_invoice_details",
            "attributes": {
              "quantity": 40,
              "unit_price": 250,
              "vat_rate": 18,
              "description": "Yazılım geliştirme (saat)"
            }
          },
          {
            "type": "sales_invoice_details",
            "attributes": {
              "quantity": 1,
              "unit_price": 1000,
              "vat_rate": 18,
              "description": "Proje yönetimi"
            }
          }
        ]
      }
    }
  }
}
```

## 📦 Products (Ürünler)

### Yeni Ürün Oluşturma
```json
{
  "data": {
    "type": "products",
    "attributes": {
      "name": "Web Sitesi Tasarım Paketi",
      "code": "WEB001",
      "unit": "paket",
      "buy_price": 2000,
      "sale_price": 5000,
      "vat_rate": 18,
      "buy_currency": "TRY",
      "sale_currency": "TRY",
      "description": "Kurumsal web sitesi tasarım ve geliştirme paketi"
    },
    "relationships": {
      "company": {
        "data": {
          "id": "COMPANY_ID",
          "type": "companies"
        }
      }
    }
  }
}
```

### Hizmet Ürünü
```json
{
  "data": {
    "type": "products",
    "attributes": {
      "name": "Yazılım Danışmanlığı",
      "code": "CONS001",
      "unit": "saat",
      "buy_price": 0,
      "sale_price": 300,
      "vat_rate": 18,
      "buy_currency": "TRY",
      "sale_currency": "TRY",
      "description": "Yazılım projeleri için danışmanlık hizmeti"
    },
    "relationships": {
      "company": {
        "data": {
          "id": "COMPANY_ID",
          "type": "companies"
        }
      }
    }
  }
}
```

## 💰 Purchase Bills (Alım Faturaları)

### Alım Faturası
```json
{
  "data": {
    "type": "purchase_bills",
    "attributes": {
      "item_type": "bill",
      "description": "Sunucu hosting hizmeti",
      "issue_date": "2024-01-15",
      "due_date": "2024-02-15",
      "currency": "TRY",
      "exchange_rate": 1,
      "withholding_rate": 0,
      "vat_withholding_rate": 0,
      "bill_series": "A",
      "bill_id": 1,
      "archived": false
    },
    "relationships": {
      "company": {
        "data": {
          "id": "COMPANY_ID",
          "type": "companies"
        }
      },
      "contact": {
        "data": {
          "id": "CONTACT_ID",
          "type": "contacts"
        }
      },
      "details": {
        "data": [
          {
            "type": "purchase_bill_details",
            "attributes": {
              "quantity": 12,
              "unit_price": 100,
              "vat_rate": 18,
              "description": "Aylık hosting hizmeti"
            }
          }
        ]
      }
    }
  }
}
```

## 🏦 Bank Accounts (Banka Hesapları)

### Banka Hesabı Oluşturma
```json
{
  "data": {
    "type": "bank_accounts",
    "attributes": {
      "name": "Ana Banka Hesabı",
      "currency": "TRY",
      "exchange_rate": 1,
      "bank_name": "Ziraat Bankası",
      "bank_branch": "Kadıköy Şubesi",
      "account_number": "12345678",
      "iban": "TR33 0001 0002 3456 7890 1234 56",
      "archived": false
    },
    "relationships": {
      "company": {
        "data": {
          "id": "COMPANY_ID",
          "type": "companies"
        }
      }
    }
  }
}
```

## 💵 Cash Accounts (Kasa Hesapları)

### Kasa Hesabı Oluşturma
```json
{
  "data": {
    "type": "cash_accounts",
    "attributes": {
      "name": "Ana Kasa",
      "currency": "TRY",
      "exchange_rate": 1,
      "archived": false
    },
    "relationships": {
      "company": {
        "data": {
          "id": "COMPANY_ID",
          "type": "companies"
        }
      }
    }
  }
}
```

## 🔍 Filter Örnekleri

### Tarih Aralığı ile Filtreleme
```
GET /v4/sales_invoices?filter[company_id]=COMPANY_ID&filter[issue_date_gte]=2024-01-01&filter[issue_date_lte]=2024-01-31
```

### Kişi Tipi ile Filtreleme
```
GET /v4/contacts?filter[company_id]=COMPANY_ID&filter[contact_type]=person&filter[account_type]=customer
```

### Ürün Kodu ile Filtreleme
```
GET /v4/products?filter[company_id]=COMPANY_ID&filter[code]=WEB001
```

### Sayfalama
```
GET /v4/sales_invoices?filter[company_id]=COMPANY_ID&page[number]=1&page[size]=20
```

## 📝 Önemli Notlar

- Tüm request'lerde `company_id` gereklidir
- Tarih formatı: `YYYY-MM-DD`
- Para birimi: `TRY`, `USD`, `EUR` gibi
- VAT oranları: `0`, `1`, `8`, `18` gibi
- Contact type: `person` veya `company`
- Account type: `customer`, `supplier`, `both`

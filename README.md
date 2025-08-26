# Paraşüt API v4 - Kapsamlı Postman Collection

Bu proje, Paraşüt API v4 ile tam kapsamlı etkileşim kurmak için hazırlanmış profesyonel Postman koleksiyonu, environment dosyası ve kullanım kılavuzlarını içerir.

## ✨ Özellikler

- ✅ **Tam Kapsamlı API Coverage**: Tüm ana kategoriler ve endpoint'ler
- ✅ **Kategorik Düzenleme**: Satışlar, Giderler, Resmileştirme, Nakit, Stok
- ✅ **Tam CRUD Operasyonları**: GET, POST, SHOW, EDIT, PUT, DELETE, PATCH
- ✅ **Otomatik Test Scripts**: Response validation ve environment güncelleme
- ✅ **Pre-request Scripts**: Otomatik tarih ve header ayarları
- ✅ **Filter & Pagination**: Gelişmiş sorgulama özellikleri
- ✅ **Include Parameters**: İlişkili verileri dahil etme
- ✅ **Collection Variables**: Token'lar collection seviyesinde saklanıyor
- ✅ **Türkçe Açıklama**: Her endpoint için detaylı Türkçe açıklama
- ✅ **Error Handling**: Kapsamlı hata yönetimi
- ✅ **Doğru JSONAPI Format**: Paraşüt API'sinin beklediği format

## 📁 Dosyalar

- `parasut-api-complete-collection.json` - Kapsamlı Postman koleksiyonu
- `parasut-api-environment.json` - Environment değişkenleri
- `README-complete.md` - Bu kapsamlı kullanım kılavuzu
- `example-requests.md` - Örnek request body'leri

## 🚀 Hızlı Başlangıç

### 1. Dosyaları İndirin
```bash
# Proje dosyalarını indirin
git clone <repo-url>
cd parasut-api-collection
```

### 2. Postman'e Import Edin

1. **Postman'i açın**
2. **"Import" butonuna tıklayın**
3. **Dosyaları seçin:**
   - `parasut-api-complete-collection.json`
   - `parasut-api-environment.json`

### 3. Environment'ı Aktif Hale Getirin
- Sol panelde "Environments" sekmesine gidin
- "Paraşüt API v4 - Kapsamlı Environment"ı seçin

### 4. İlk Testi Yapın
1. **🔐 Authentication > Client Credentials Token**'ı çalıştırın
2. **Access token otomatik kaydedilecek**
3. **🏢 Companies > Get Companies** ile API bağlantısını test edin

## 🔧 Environment Değişkenleri

### Gerekli Değişkenler
| Değişken | Açıklama | Tip |
|----------|----------|-----|
| `client_id` | API Client ID | Secret |
| `client_secret` | API Client Secret | Secret |
| `username` | Paraşüt kullanıcı e-posta (Password grant için) | Default |
| `password` | Paraşüt şifre (Password grant için) | Secret |

### Otomatik Doldurulan Değişkenler
| Değişken | Açıklama |
|----------|----------|
| `access_token` | API erişim token'ı |
| `refresh_token` | Token yenileme token'ı |
| `company_id` | Şirket ID |
| `contact_id` | Müşteri/Tedarikçi ID |
| `product_id` | Ürün ID |
| `warehouse_id` | Depo ID |
| `stock_movement_id` | Stok Hareket ID |
| `inventory_level_id` | Stok Seviye ID |
| `shipment_document_id` | İrsaliye ID |
| `e_invoice_id` | E-Fatura ID |
| `e_invoice_inbox_id` | Gelen E-Fatura ID |
| `transaction_id` | İşlem ID |
| `current_date` | Bugünün tarihi (YYYY-MM-DD) |
| `due_date` | Vade tarihi (30 gün sonrası) |
| `new_due_date` | Yeni vade tarihi (60 gün sonrası) |

## 📋 API Kategorileri ve Endpoint'leri

### 🔐 Authentication (Kimlik Doğrulama)
- `POST /oauth/token` - Client Credentials Token
- `POST /oauth/token` - Password Grant Token  
- `POST /oauth/token` - Refresh Token

#### ✅ Güncellenmiş Authentication Format

**Password Grant için doğru format:**
```bash
curl -X POST "https://api.parasut.com/oauth/token" \
  -H "Content-Type: application/json" \
  -d '{
    "grant_type": "password",
    "client_id": "YOUR_CLIENT_ID",
    "client_secret": "YOUR_CLIENT_SECRET",
    "username": "PARASUT_LOGIN_EMAIL",
    "password": "PARASUT_PASSWORD",
    "redirect_uri": "urn:ietf:wg:oauth:2.0:oob"
  }'
```

**Önemli değişiklikler:**
- Content-Type: `application/json` (form-urlencoded değil)
- Request body: JSON formatında
- Password grant için `redirect_uri: "urn:ietf:wg:oauth:2.0:oob"` zorunlu
- Token'lar artık collection variables'a kaydediliyor (`pm.collectionVariables.set`)

### 🏢 Companies (Şirketler)
- `GET /v4/companies` - Şirket listesi
- `GET /v4/companies/{id}` - Şirket detayı

### 💰 Satışlar (Sales)

#### 📄 Sales Offers (Teklifler)
- `GET /v4/{company_id}/sales_offers` - Teklif listesi
- `GET /v4/{company_id}/sales_offers/{id}` - Teklif detayı
- `POST /v4/{company_id}/sales_offers` - Yeni teklif
- `PUT /v4/{company_id}/sales_offers/{id}` - Teklif güncelle
- `DELETE /v4/{company_id}/sales_offers/{id}` - Teklif sil
- `PATCH /v4/{company_id}/sales_offers/{id}/update_status` - Durum güncelle

#### 🧾 Sales Invoices (Satış Faturaları)
- `GET /v4/{company_id}/sales_invoices` - Fatura listesi
- `GET /v4/{company_id}/sales_invoices/{id}` - Fatura detayı
- `POST /v4/{company_id}/sales_invoices` - Yeni fatura
- `PUT /v4/{company_id}/sales_invoices/{id}` - Fatura güncelle
- `DELETE /v4/{company_id}/sales_invoices/{id}` - Fatura sil
- `PATCH /v4/{company_id}/sales_invoices/{id}/cancel` - Fatura iptal
- `PATCH /v4/{company_id}/sales_invoices/{id}/recover` - İptal geri al
- `POST /v4/{company_id}/sales_invoices/{id}/payments` - Ödeme ekle

### 💸 Giderler (Expenses)

#### 💰 Purchase Bills (Alım Faturaları)
- `GET /v4/{company_id}/purchase_bills` - Alım faturası listesi
- `GET /v4/{company_id}/purchase_bills/{id}` - Alım faturası detayı
- `POST /v4/{company_id}/purchase_bills` - Yeni alım faturası
- `PUT /v4/{company_id}/purchase_bills/{id}` - Alım faturası güncelle
- `DELETE /v4/{company_id}/purchase_bills/{id}` - Alım faturası sil
- `POST /v4/{company_id}/purchase_bills/{id}/payments` - Ödeme ekle

### 📋 Resmileştirme (E-Documents)

#### 📧 E-Invoices (E-Faturalar)
- `GET /v4/{company_id}/e_invoices` - E-Fatura listesi
- `GET /v4/{company_id}/e_invoices/{id}` - E-Fatura detayı
- `POST /v4/{company_id}/e_invoices` - Yeni E-Fatura

#### 📥 E-Invoice Inboxes (Gelen E-Faturalar)
- `GET /v4/{company_id}/e_invoice_inboxes` - Gelen E-Fatura listesi
- `GET /v4/{company_id}/e_invoice_inboxes/{id}` - Gelen E-Fatura detayı

### 💳 Nakit (Cash & Banking)

#### 🏦 Accounts (Hesaplar)
- `GET /v4/{company_id}/accounts` - Tüm hesaplar
- `GET /v4/{company_id}/accounts?filter[account_type]=bank` - Banka hesapları
- `GET /v4/{company_id}/accounts?filter[account_type]=cash` - Kasa hesapları
- `GET /v4/{company_id}/accounts/{id}` - Hesap detayı
- `POST /v4/{company_id}/accounts` - Yeni hesap
- `PUT /v4/{company_id}/accounts/{id}` - Hesap güncelle
- `DELETE /v4/{company_id}/accounts/{id}` - Hesap sil

#### 💸 Transactions (İşlemler)
- `GET /v4/{company_id}/transactions` - İşlem listesi
- `GET /v4/{company_id}/transactions/{id}` - İşlem detayı
- `POST /v4/{company_id}/transactions` - Yeni işlem
- `PUT /v4/{company_id}/transactions/{id}` - İşlem güncelle
- `DELETE /v4/{company_id}/transactions/{id}` - İşlem sil

### 📦 Stok (Inventory)

#### 🏷️ Products (Ürünler)
- `GET /v4/{company_id}/products` - Ürün listesi
- `GET /v4/{company_id}/products/{id}` - Ürün detayı
- `POST /v4/{company_id}/products` - Yeni ürün
- `PUT /v4/{company_id}/products/{id}` - Ürün güncelle
- `DELETE /v4/{company_id}/products/{id}` - Ürün sil

#### 🏭 Warehouses (Depolar)
- `GET /v4/{company_id}/warehouses` - Depo listesi
- `GET /v4/{company_id}/warehouses/{id}` - Depo detayı
- `POST /v4/{company_id}/warehouses` - Yeni depo
- `PUT /v4/{company_id}/warehouses/{id}` - Depo güncelle
- `DELETE /v4/{company_id}/warehouses/{id}` - Depo sil

#### 📊 Stock Movements (Stok Hareketleri)
- `GET /v4/{company_id}/stock_movements` - Stok hareket listesi
- `GET /v4/{company_id}/stock_movements/{id}` - Stok hareket detayı
- `POST /v4/{company_id}/stock_movements` - Yeni stok hareketi
- `PUT /v4/{company_id}/stock_movements/{id}` - Stok hareketi güncelle
- `DELETE /v4/{company_id}/stock_movements/{id}` - Stok hareketi sil

#### 📈 Inventory Levels (Stok Seviyeleri)
- `GET /v4/{company_id}/inventory_levels` - Stok seviye listesi
- `GET /v4/{company_id}/inventory_levels/{id}` - Stok seviye detayı

#### 📋 Shipment Documents (İrsaliyeler)
- `GET /v4/{company_id}/shipment_documents` - İrsaliye listesi
- `GET /v4/{company_id}/shipment_documents/{id}` - İrsaliye detayı
- `POST /v4/{company_id}/shipment_documents` - Yeni irsaliye
- `PUT /v4/{company_id}/shipment_documents/{id}` - İrsaliye güncelle
- `DELETE /v4/{company_id}/shipment_documents/{id}` - İrsaliye sil

### 👥 Contacts (Müşteri/Tedarikçi)
- `GET /v4/{company_id}/contacts` - Müşteri/Tedarikçi listesi
- `GET /v4/{company_id}/contacts/{id}` - Müşteri/Tedarikçi detayı
- `POST /v4/{company_id}/contacts` - Yeni müşteri/tedarikçi
- `PUT /v4/{company_id}/contacts/{id}` - Müşteri/tedarikçi güncelle
- `DELETE /v4/{company_id}/contacts/{id}` - Müşteri/tedarikçi sil
- `PATCH /v4/{company_id}/contacts/{id}/archive` - Arşivle
- `PATCH /v4/{company_id}/contacts/{id}/unarchive` - Arşivden çıkar

## 🔍 Filter & Search Örnekleri

### Tarih Aralığı ile Filtreleme
```
GET /v4/{company_id}/sales_invoices?filter[issue_date_gte]=2024-01-01&filter[issue_date_lte]=2024-01-31
```

### Müşteri/Tedarikçi Filtreleme
```
GET /v4/{company_id}/contacts?filter[name]=ABC&filter[email]=@example.com&filter[account_type]=customer
```

### Ürün Arama
```
GET /v4/{company_id}/products?filter[code]=WS001&filter[name]=Web&sort=name
```

### Stok Hareket Filtreleme
```
GET /v4/{company_id}/stock_movements?filter[product_id]=123&filter[warehouse_id]=456&filter[date_gte]=2024-01-01
```

### Sayfalama
```
GET /v4/{company_id}/sales_invoices?page[number]=1&page[size]=20
```

### İlişkili Verileri Dahil Etme
```
GET /v4/{company_id}/sales_invoices?include=contact,details,details.product,payments
```

## 🛠️ Kullanım Senaryoları

### 1. Temel Satış Akışı
```javascript
// 1. Token al
POST /oauth/token (client_credentials)

// 2. Şirketleri listele
GET /v4/companies

// 3. Ürün oluştur
POST /v4/{company_id}/products

// 4. Müşteri oluştur
POST /v4/{company_id}/contacts

// 5. Teklif oluştur
POST /v4/{company_id}/sales_offers

// 6. Teklifi faturaya dönüştür
POST /v4/{company_id}/sales_invoices

// 7. Ödeme ekle
POST /v4/{company_id}/sales_invoices/{id}/payments
```

### 2. Stok Yönetimi Akışı
```javascript
// 1. Depo oluştur
POST /v4/{company_id}/warehouses

// 2. Ürün oluştur
POST /v4/{company_id}/products

// 3. Stok girişi yap
POST /v4/{company_id}/stock_movements

// 4. Stok seviyelerini kontrol et
GET /v4/{company_id}/inventory_levels

// 5. İrsaliye oluştur
POST /v4/{company_id}/shipment_documents
```

### 3. E-Fatura Akışı
```javascript
// 1. Satış faturası oluştur
POST /v4/{company_id}/sales_invoices

// 2. E-Fatura oluştur
POST /v4/{company_id}/e_invoices

// 3. Gelen e-faturaları kontrol et
GET /v4/{company_id}/e_invoice_inboxes
```

## 📝 Önemli Notlar

### Rate Limiting
- 10 saniyede maksimum 10 istek
- Rate limit aşımı durumunda 429 hatası alınır

### Token Yönetimi
- Access token 2 saat geçerlidir
- Refresh token ile yeni token alınabilir
- Token expire olduğunda 401 hatası alınır
- Token'lar collection variables'a kaydediliyor

### Veri Formatları
- **Tarih**: `YYYY-MM-DD` formatında
- **Para**: `TRY`, `USD`, `EUR` gibi
- **KDV Oranı**: `0`, `1`, `8`, `18` gibi
- **JSONAPI**: Tüm request'ler JSONAPI formatında olmalıdır

### Error Handling
```javascript
// Başarılı response
{
  "data": { ... },
  "included": [ ... ],
  "meta": { ... }
}

// Hata response
{
  "errors": [
    {
      "title": "Validation Error",
      "detail": "Field is required",
      "source": {
        "pointer": "/data/attributes/name"
      }
    }
  ]
}
```

## 🆘 Hata Kodları

| Kod | Açıklama | Çözüm |
|-----|----------|-------|
| `200` | Başarılı | - |
| `201` | Oluşturuldu | - |
| `204` | İçerik yok (silindi) | - |
| `400` | Geçersiz istek | Request body'yi kontrol edin |
| `401` | Yetkisiz | Token'ı yeniden alın |
| `403` | Yasak | Yetkilerinizi kontrol edin |
| `404` | Bulunamadı | URL ve ID'leri kontrol edin |
| `422` | İşlenemeyen varlık | Validation hatalarını kontrol edin |
| `429` | Çok fazla istek | Rate limit'e ulaştınız, bekleyin |

## 🔄 Otomatik İşlemler

### Pre-request Script
```javascript
// Tarih değişkenlerini otomatik ayarla
const today = new Date();
pm.environment.set('current_date', today.toISOString().split('T')[0]);

// Authorization header ekle (Collection Variables'dan)
if (pm.collectionVariables.get('access_token')) {
    pm.request.headers.add({
        key: 'Authorization',
        value: 'Bearer ' + pm.collectionVariables.get('access_token')
    });
}
```

### Test Script Örneği
```javascript
// Response kontrolü
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

// Data extraction (Collection Variables'a)
if (pm.response.code === 200) {
    const response = pm.response.json();
    if (response.data && response.data.length > 0) {
        pm.collectionVariables.set('contact_id', response.data[0].id);
    }
}

// Token extraction
if (pm.response.code === 200) {
    const response = pm.response.json();
    if (response.access_token) {
        pm.collectionVariables.set('access_token', response.access_token);
        if (response.refresh_token) {
            pm.collectionVariables.set('refresh_token', response.refresh_token);
        }
    }
}
```

## 📚 Ek Kaynaklar

- [Paraşüt API v4 Dokümantasyonu](https://apidocs.parasut.com/)
- [JSONAPI Spesifikasyonu](https://jsonapi.org/)
- [Postman Learning Center](https://learning.postman.com/)
- [OAuth2 Standardı](https://oauth.net/2/)

## 🤝 Destek

### Sorun Giderme
1. **Token hataları**: Client credentials'ları kontrol edin
2. **400 hataları**: Request body formatını kontrol edin
3. **404 hataları**: URL ve ID'leri kontrol edin
4. **Rate limiting**: 10 saniye bekleyin

### İletişim
- [Paraşüt Destek](mailto:destek@parasut.com)
- [API Dokümantasyon](https://apidocs.parasut.com/)

---

**🎉 Kapsamlı Paraşüt API entegrasyonunuz için hazır!**

Bu collection ile Paraşüt API'sinin tüm özelliklerini kullanabilir, tam CRUD operasyonları gerçekleştirebilir ve profesyonel entegrasyonlar geliştirebilirsiniz.

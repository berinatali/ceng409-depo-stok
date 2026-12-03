# ceng409-depo-stok
# Mobil Depo ve Stok Takip Sistemi

CENG 409 dersi projesi. Depo stok giriş, çıkış ve transfer işlemlerini telefon tarayıcısından yapmayı, her hareketi kullanıcı bilgisiyle kaydetmeyi ve kamerayla barkod/QR okutmayı sağlayan bir web uygulamasıdır.

**Canlı adres:** [https://BURAYA-VERCEL-ADRESI.vercel.app](https://vercel.com/stok-matik/ceng409-depo-stok-dalq)

## Özellikler
- E-posta ve şifreyle giriş; iki rol: **depo personeli** ve **depo sorumlusu**
- Ürün arama: stok kodu, ad (kısmi eşleşme) veya barkod
- Kamerayla **barkod / QR okuma** (Stok, İşlem ve Ürün ekranlarında)
- Stok girişi, stok çıkışı ve depo/raf arası transfer
- Güncel toplam stok ve konum bazlı dağılım
- Silinemeyen, değiştirilemeyen hareket geçmişi (işlemi yapan kullanıcıyla)
- Kritik stok uyarısı (sorumlu)
- Ürün ekleme ve pasifleştirme (sorumlu)
- Telefon ekranına uyumlu (360 px ve üzeri) arayüz

## Teknolojiler
| Katman | Araç |
|---|---|
| Arayüz | Saf HTML, CSS ve JavaScript (derleme adımı yok) |
| Barkod/QR | [html5-qrcode](https://github.com/mebjas/html5-qrcode) |
| Veritabanı ve giriş | Supabase (PostgreSQL, Auth, Row Level Security) |
| Yayın | GitHub + Vercel |

## Mimari
```
Telefon tarayıcısı  ──►  Supabase (Auth + PostgreSQL)
   index.html              ├─ RLS politikaları: yetki kontrolü
   (Vercel'de yayında)     ├─ Tetikleyici: stok hareketi → stok tablosunu günceller
                           └─ CHECK kuralı: stok negatife düşemez
```
Yetki ve iş kuralları arayüzde değil, veritabanında uygulanır (NFR-03). Arayüzde bir düğmenin gizlenmesi tek başına koruma sayılmaz.

## Veritabanı
`profiles`, `warehouses`, `locations`, `products`, `stock`, `stock_movements` tabloları ile `v_stock_detail` ve `v_low_stock` görünümleri.
- `stock` tablosuna istemci yazamaz; yalnızca `stock_movements` ekleme tetikleyicisi günceller.
- `stock_movements` için güncelleme ve silme politikası yoktur; hata ters hareketle düzeltilir (BR-03).
- Her hareket `created_by` ve benzersiz `request_key` taşır (BR-08).

## Roller
| İşlem | Personel | Sorumlu |
|---|:-:|:-:|
| Ürün arama, stok sorgulama | ✔ | ✔ |
| Giriş, çıkış, transfer | ✔ | ✔ |
| Hareket geçmişini görme | ✔ | ✔ |
| Kritik stok listesi | | ✔ |
| Ürün ekleme / pasifleştirme | | ✔ |

## Kodlanan kötü durum senaryoları
| No | Senaryo | Davranış |
|---|---|---|
| SC-01 | Ürün bulunamadı | "Ürün bulunamadı, kodu kontrol edin" ve benzer ürün önerisi |
| SC-02 | Stoktan fazla çıkış | "Yetersiz stok: mevcut X, istenen Y"; stok değişmez |
| SC-03 | Çift gönderim | Aynı `request_key` ikinci kez kabul edilmez; "Bu işlem zaten kaydedildi" |
| SC-05 | Eşzamanlı işlem | Satır güncellemesi atomiktir; ikinci işlem yetersiz stok alır |
| SC-09 | Yetkisiz işlem | RLS reddeder; "Bu işlem için yetkiniz yok" |
| SC-10 | Yanlış miktar/birim | Ondalık ve sıfır reddedilir; çok büyük miktarda onay sorulur |
| SC-11 | Pasif ürün | "Ürün pasif, işlem yapılamaz" |

## Kurulum
1. Supabase'de yeni proje oluşturun; SQL Editor'de veritabanı betiğini, ardından `migration.sql` dosyasını çalıştırın.
2. `config.js` içine proje URL'sini ve **publishable** anahtarı yazın.
3. Depoyu GitHub'a yükleyin, Vercel'de içe aktarın (Framework: *Other*, build komutu boş).
4. Supabase > Authentication > URL Configuration bölümüne Vercel adresini ekleyin.
5. Uygulamadan kayıt olduktan sonra kendinizi sorumlu yapın:
   ```sql
   update public.profiles set role = 'sorumlu'
   where id = (select id from auth.users where email = 'EPOSTA_ADRESINIZ');
   ```

Kamera erişimi yalnızca HTTPS'te çalışır; Vercel adresi buna uygundur.

## Güvenlik
- Depoda yalnızca Supabase URL'si ve **publishable** anahtar bulunur; bunlar istemci kodunda olmak üzere tasarlanmıştır.
- `service_role` veya başka bir gizli anahtar depoya **konmaz** (NFR-04).
- Tüm tablolarda Row Level Security açıktır.

## Test hesapları
| Rol | E-posta | Şifre |
|---|---|---|
| Sorumlu | akkilicnisa@gmail.com | nisa123 |
| Personel | huseyingorkemozcan@gmail.com | görkem123 |

Örnek ürün barkodları: `8690000000011` (URN-001) ile `8690000000059` (URN-005). Veriler sentetiktir.

## Proje yapısı
```
index.html      Uygulamanın tamamı (arayüz + mantık)
config.js       Supabase URL ve publishable anahtar
migration.sql   request_key sütunu (çift gönderim koruması)
README.md       Bu dosya
```

## Kapsam dışı ve sonraki adımlar
- Sayım ve stok farkı onayı (FR-10, SC-07)
- İki aşamalı transfer: "yolda" ve "teslim alındı" (BR-06)
- Hareket geçmişinde kullanıcı, ürün ve tarih filtreleri (FR-11'in kalan kısmı)
- Çevrimdışı çalışma, muhasebe/ERP entegrasyonu ve mağaza yayını bu projenin kapsamında değildir.

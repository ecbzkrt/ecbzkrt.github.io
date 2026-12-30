# Okur yorumlarını yayımlama

Okur Defteri Formspree üzerinden mesaj almaya devam eder. Gönderilen mesajlar otomatik olarak sitede yayımlanmaz.

## Yayımlama izni

Formda yeni eklenen isteğe bağlı onay kutusu, okurun yorumunun adı veya takma adıyla sitede yayımlanmasına izin verip vermediğini kaydeder.

Bir yorumu yayımlamadan önce:
1. Formspree'de gelen mesajı oku.
2. Mesaj sahibinin yayımlama kutusunu işaretlediğini kontrol et.
3. İçeriği yayımlamaya uygun bulduğunda aşağıdaki JSON dosyasına ekle.
4. Değişiklikleri GitHub'a kaydet.

## Dosya

Yorumlar `assets/okur-yorumlari.json` dosyasında tutulur. Dosyanın başlangıç içeriği boş listedir: `[]`.

Onaylı bir yorum için şu yapıyı kullan:

```json
[
  {
    "name": "Okurun adı veya takma adı",
    "book": "Kırık Pusula",
    "message": "Yayımlanmasına izin verilen yorum metni.",
    "consent": true,
    "approved": true
  }
]
```

Birden fazla yorum eklemek için nesneleri virgülle ayır. JSON sözdiziminde son nesneden sonra virgül bırakma.

- `consent: true`: Okur yayımlanmasına izin vermiştir.
- `approved: true`: Yazar yorumu kontrol edip yayımlamayı onaylamıştır.
- Bu iki alanın ikisi de true değilse yorum sitede görünmez.
- E-posta adresi bu dosyaya eklenmez.

Yorumlar sayfası güvenlik için yalnızca metin olarak görüntülenir; HTML kodu çalıştırılmaz.

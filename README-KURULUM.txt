ECE BOZKURT — YENİ DİJİTAL EVREN

Bu sürümde eklenenler:
- Günlük açılış animasyonu (oturum başına bir kez; atlama seçeneği var)
- Kırık Pusula ve Ölüm Nefesi için kitap evreni bağlantıları
- Sağ alttaki yıldız simgesinden açılan gizli oda ve üç mektup
- Okur defteri mesaj formu

OKUR DEFTERİNİ ETKİNLEŞTİRME
GitHub Pages statik site barındırır; form gönderilerini saklamak için harici bir form servisi gerekir. Formspree hesabında yeni bir form oluştur:
https://formspree.io/

Formspree'nin verdiği endpoint şu biçimde olur:
https://formspree.io/f/FORM_ID

index.html dosyasında şu alanı bul:
action="https://formspree.io/f/FORM_ID"

FORM_ID bölümünü kendi form kimliğinle değiştir ve index.html dosyasını tekrar kaydet. Sonrasında okur defterine gönderilen mesajlar Formspree hesabına gelir. Mesajları orada kontrol edip uygun gördüklerini yayımlayabilirsin.

NOTLAR
- Form endpointi tanımlanmadan ziyaretçi mesajları gönderilemez.
- Gizli oda bir keşif/etkileşim alanıdır; parola veya erişim güvenliği sağlamaz.
- Günlük açılışı sessionStorage ile tarayıcı oturumu içinde bir kez gösterilir.
- Sitedeki görsel varlıklar mevcut assets klasörünü kullanır. Kitap kapaklarını ve karakter görsellerini silme.
- Mobil uyum ve prefers-reduced-motion tercihi desteklenir.

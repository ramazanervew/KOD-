**Proje: Tek-endpoint Mesajlaşma API (Prototip)**

- **Amaç:** Tek bir açık endpoint (`/eses1428`) üzerinden çalışan, kullanıcı kaydı, giriş, arkadaş isteği, mesajlaşma (metin, URL, foto, video, ses) ve engelleme gibi temel sosyal özellikleri gösteren prototip API.

- **Durum:** Bu depo prototip olarak hazırlanmıştır. Sunucu örneği `main.py` ile sağlanacaktır (henüz eklenmedi). Veriler SQLite ile saklanacak; dosyalar (foto/video/ses) için dosya deposu kullanılacaktır.

**Özellikler (hedeflenen):**
- Tek endpoint: `/eses1428` (API'nin tek erişim noktası olarak davranır)
- Hesap oluşturma: `isim` ve `şifre` ile kayıt
- Hesap girişi: kayıtlı `isim` + `şifre` ile oturum açma
- Arkadaş isteği gönderme/kabul/engelleme
- Mesajlaşma: metin, URL paylaşımı, fotoğraf, video, ses mesajı
- 7/24 çalışacak şekilde tasarım (üretimde uygun altyapı gerekir)

**Çalıştırma (yerel, prototip):**
1. Sanal ortam oluşturun ve etkinleştirin:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

2. Gereksinimleri yükleyin (repository `requirements.txt` eklendiğinde):

```bash
pip install -r requirements.txt
```

3. Uvicorn ile çalıştırın (örnek):

```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

4. Tek endpoint'e istekler `POST` ile `/eses1428` üzerine gönderilecektir. Daha detaylı kullanım ve JSON şeması `main.py` eklendiğinde dökümante edilecektir.

**Güvenlik ve Sınırlamalar:**
- Bu proje prototiptir; gerçek bir üretim sisteminde TLS, rate limiting, şifreleme, güvenli dosya depolama ve yetkilendirme (JWT vb.) gereklidir.
- Parolalar asla düz metin saklanmamalıdır — hash ve tuzlama kullanılmalıdır.

**Sonraki adımlar (isteğe bağlı, yapılacaklar):**
- `main.py` implementasyonu: endpoint iş mantığı, kullanıcı yönetimi, mesajlar
- `requirements.txt` içinde `fastapi`, `uvicorn`, `sqlalchemy` veya `databases`, `alembic` (opsiyonel) eklenmesi
- SQLite ve dosya deposu entegrasyonu
- Basit istemci örneği veya Postman koleksiyonu

Eğer isterseniz hemen `main.py` dosyasını oluşturup prototip endpoint'i çalışır hale getireyim; devam etmemi ister misiniz?


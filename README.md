# vegeta
# RetroIR

Reklamsız, çevrimdışı çalışan ve eski tüplü (CRT) televizyonlar için kızılötesi (IR) uzaktan kumanda projesi.

## Amaç
Eski tüplü TV'lerin (Regal, Vestel, Arçelik, Beko, Sony Trinitron, Philips vb.) kızılötesi kodlarını açık bir JSON veritabanında toplamak ve Android `ConsumerIrManager` tabanlı kumanda iskeleti sunmak.

## Depo Yapısı
- `ir_codes/` — Cihaz bazlı IR sinyal tanımları (JSON)
- `src/IrController.kt` — Android IR gönderim sınıfı taslağı
- `LICENSE` — MIT Lisansı

## Durum
İlk sürüm (`v0.1.0`) hazırlanıyor; topluluk katkılarıyla IR profilleri genişletilecek.

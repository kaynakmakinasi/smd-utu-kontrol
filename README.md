# SMD Ütü Kontrol (ESP32-S3 BLE 5.0 Reflow & Sıcak Tabla)

220V / 2000W SMD Reflow Lehimleme & Sabit Sıcak Tabla kontrol sistemi için çapraz platform (Android, Windows, Linux & Web Bluetooth) kontrol uygulaması ve kılavuz sayfası.

- **Canlı İndirme & Kılavuz Sayfası (QR):** https://kaynakmakinasi.github.io/smd-utu-kontrol/
- **Tarayıcıdan Direkt Kontrol (Web BLE):** https://kaynakmakinasi.github.io/smd-utu-kontrol/app/
- **Kurulum Paketleri (APK / Windows ZIP / Linux TAR.GZ):** [GitHub Releases](https://github.com/kaynakmakinasi/smd-utu-kontrol/releases)

## Özellikler
- **ESP32-S3 CrowPanel Advance 2.8"** — Saf ESP-IDF C yazılımı, 15.5s ileri bakış + rampa ileri beslemeli JEDEC Reflow kontrolü (SAC305 MAE ~1.2 °C).
- **Güvenlik Kilidi & Hesap Verebilirlik:** Her güç açılışında kilitli açılır; Google kimlik doğrulaması, zorunlu güvenlik kuralları onayı ve bulut/kara-kutu kullanım kaydı ile kilit açılır.
- **Donanım Korumaları:** 315 °C aşırı sıcaklık kesmesi, termokupl kopma koruması, 10 dakika Sıcak Tabla unutma koruması, >50 °C yanık uyarısı, 5 sn Watchdog ve Admin PIN korumalı BLE OTA.

# FORMA — Fitness & Nutrition Web App

Mobile-first, GitHub Pages üzerinde yayınlanabilecek başlangıç projesi.

## İçerik
- İlk açılışta kullanıcı tanıma/onboarding akışı
- Mobil uyumlu arayüz
- Fotoğraflı, sağa-sola kaydırmalı yemek tercih keşfi
- Ana sayfa, beslenme, antrenman, AI koç ve profil ekranları
- Öğün ekleme ve kalori toplamı
- Su tüketimi takibi
- Demo profilini tarayıcıda `localStorage` ile saklama

## GitHub Pages ile yayınlama
1. GitHub'da yeni bir repository oluştur.
2. Bu klasördeki dosyaların tamamını repository'nin kök dizinine yükle.
3. Repository içinde **Settings → Pages** bölümünü aç.
4. **Deploy from a branch** seç.
5. Branch olarak `main`, klasör olarak `/ (root)` seçip kaydet.
6. GitHub Pages adresinin oluşmasını bekle.

## Önemli: Bu ilk sürümün sınırları
Bu proje çalışan bir frontend prototipidir. AI sohbeti şimdilik örnek cevaplar üretir; gerçek bir AI API bağlantısı yoktur. Gerçek kullanıcı hesapları, bulut veritabanı, barkod veritabanı, canlı market fiyatları, fotoğrafla besin analizi ve akıllı saat bağlantıları henüz entegre edilmemiştir.

Bu özellikleri güvenli biçimde eklemek için backend, kimlik doğrulama, veritabanı ve ilgili servis/API bağlantıları gerekir. Gizli API anahtarlarını asla GitHub Pages üzerinde yayınlanan JavaScript dosyalarına koyma.

## Geliştirme
Bu sürüm herhangi bir build aracı gerektirmez. `index.html` dosyasını tarayıcıda açarak deneyebilirsin. Yayınlamak için dosyaları GitHub Pages'e yüklemen yeterlidir.

# Devir notu — 3 Aralık 2026

Yeni bir oturuma geçerken nerede kaldığımızın özeti. Kalıcı kurallar ve site bilgileri `CLAUDE.md`'de, plan `docs/PLAN.md`'de.

## Genel durum

Beş sitenin hepsi yayında. Hepsi tek sunucuda: İsimtescil VDS 185.33.234.70, Windows Server 2019, IIS, .NET 8.

| Site | Durum |
| --- | --- |
| Locktech (locktech.com.tr) | Yayında. **Dokunulmayacak** ("locktech elleme"). |
| Selçuklu Turizm, Ankara Otobüs Kirala, Ankara Turizm Transfer | Yayında; tek uygulama (`src/Tasimacilik`), marka gelen alan adına göre seçiliyor. |
| Ankara Kültür Gezi (acenta) | Yayında, SSL'li; ankarakulturgezi.com, .com.tr ve kulturgezi.com.tr. Panelde 2 tur yayında. |

Not: `CLAUDE.md`'deki "Mevcut durum ve sıra" bölümü ile "VPS henüz alınmadı / Windows Server 2022" satırları eski kaldı; güncellenmeli.

## Yayın akışı (her değişiklikte)

1. Dal aç (`ozellik/...` ya da `duzeltme/...`), değişikliği yap, yerelde dene.
2. Dosya listesi ve Türkçe commit mesajını Halil'e göster; onay gelince commit, PR, birleştir.
3. Paket: `.\araclar\yayin-paketi.ps1 -Proje Tasimacilik` (ya da `Acenta`) → `publish\sunucu\<proje>.zip`.
4. Halil zip'i sunucuya kopyalar ve `.\sunucu-kurulum.ps1 -Site <Proje> -Islem Guncelle` çalıştırır.
5. "Yükledim" deyince canlı siteyi HTTP ile kontrol et (dosya boyutlarını yereldekiyle karşılaştırmak işe yarıyor).

## Son yapılanlar (PR #18–#22)

- **Kendi araç fotoğrafları:** Sprinter (19), Sultan (31), Travego (46), Temsa Safir (54) ve iki ortam fotoğrafı (Göreme'de otobüs, limanda otobüsler) firmanın kendi fotoğrafları.
  - Arka planları ChatGPT ile tek tip ortama alındı: asfalt, çit, yeşil ağaçlar.
  - Bulanık plakalar yerine site adresli plaka, başka firma logoları yerine marka logosu kondu.
  - Her marka için ayrı dosya: `src/Tasimacilik/wwwroot/img/filo/{selcuklu,otobuskirala,transfer}/`. Kod tarafında `Fotograf.Yol(marka)` seçiyor.
- **Filo:** Filoda MAN Lion's Coach yerine Temsa Safir var.
- **Servis sayfası:** Otobüs Kirala'ya "Personel ve Öğrenci Servisi" hizmet sayfası eklendi (beyaz minibüs fotoğrafı).
- **Kongre sayfası:** Külliye fotoğrafı kaldırıldı, yerine Temsa Safir kondu.
- **Transfer banner'ı:** Ana sayfa banner'ında (V-Class, temsili) pikselli plaka yerine ankaraturizmtransfer.com plakası kondu.
- **Adres:** İvedik OSB Mah. 1362 Cad. No:34, Yenimahalle / Ankara. Kodda varsayılan olarak var; acentada panelden de kaydedildi.
  - Taşımacılıkta panelde kayıtlı boş adres yok, varsayılan görünüyor.
- **TÜRSAB belgesi:** Belgedeki ünvan "Deniz Yağmurum Turizm", belge sahibi "Anadolu Selçuklu Organizasyon Araç Kiralama Turizm Taşımacılık ve Ticaret Ltd. Şti.", A Grubu, no 15385. Halil sitelerde "Anadolu Selçuklu Organizasyon Turizm" kalsın dedi.

## Fotoğraf yöntemi (yeni fotoğraf gelirse)

- **Görüntü düzenleme:** ChatGPT, Codex CLI üzerinden:
  `codex exec --skip-git-repo-check -s read-only "<istek>" -i foto.jpg logo-<marka>.png plaka-<marka>.png`
  - İstem dosyalardan önce yazılmalı; `-i` sonraki her şeyi dosya sayar.
  - Çıktı `~/.codex/generated_images/...png` (1536×1024) olarak çıkıyor; siteye 1400×933 JPEG kaliteyle konuyor.
- **Logo ve plaka görselleri:** `MarkaKatalogu.cs`'teki sembol, yazı ve renklerden üretildi; HTML, headless Chrome ile PNG'ye çevrildi. Plaka: mavi TR şeridi ve site adresi (Barlow Condensed).
- **Kontrol:** ChatGPT yazıları bozabiliyor; bir keresinde Travego'daki telefonu "89 11" yaptı. Her çıktıda plaka, logo ve telefon yakından kontrol edilmeli, yanlışsa asıl fotoğraftan yama yapılmalı.
- **Yardımcı betikler:** Geçici klasörde kaldı, kalıcı değil; gerekirse yeniden yazılır.

## Açık işler

- **Tur fiyat ve tarihleri (acenta):** Panele girilen 2 turun fiyat ve tarihleri tahmini; Halil gerçekleriyle düzeltecek, yeni turları "Kopyala" ile ekleyebilir.
  - Safranbolu 1.450 ₺; Kapadokya 4.950 ₺.
- **Form e-postaları (SMTP):** İletişim ve teklif formları e-posta göndermiyor. Gmail uygulama şifresi gerekiyor; şifreyi Halil panele kendisi girecek.
- **Acenta yedeği:** İlk yedeğin alındığı doğrulanmadı (`C:\yedekler\acenta\yedek.log` son satırı).
- **Vito ve Tourismo:** Fotoğrafları hâlâ temsili (Wikimedia). Kendi fotoğrafları gelirse aynı yöntemle eklenecek. İstenirse temsililere de yalnızca site adresli plaka konabilir; logo konmamalı.
- **Servis yetkisi:** Personel ve öğrenci servisi için S yetki belgesi gerekir (D2 kapsamaz). Sayfada belge iddiası yok; belge varsa eklenebilir.
- **Sunucuda eski dosyalar:** `img/filo/lions.jpg` ve eski düz klasördeki fotoğraflar sunucuda duruyor; hiçbir sayfa kullanmıyor, zararsız.

## Çalışma kuralları (hatırlatma)

- **Commit ve PR:** Halil'in onayı olmadan yapılmaz. Commit'e "Co-Authored-By", PR'a "Generated with Claude Code" eklenmez.
- **Şifre:** Hiçbir şifreyi Claude yazmaz; panel girişini Halil yapar.
- **Kişi adı:** Sitelerde kişi adı geçmez.
- **Tasarım onayı:** Tasarım değişikliğinde önce örnek gösterilir, onay alınır.

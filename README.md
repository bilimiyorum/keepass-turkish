# keepass-turkish
Consistent, up-to-date Turkish localization (Turkish.lngx) for KeePass 2.x with UI layout and terminology fixes.
# KeePass Türkçe Dil Paketi (Turkish Localization for KeePass)

![Target Version](https://img.shields.io/badge/KeePass-v2.62-blue)
![Translation Version](https://img.shields.io/badge/Translation-v1.0-green)
![Language](https://img.shields.io/badge/Language-Turkish-red)

[KeePass Password Safe](https://keepass.info/) (2.x) için hazırlanmış; terim birliği sağlanmış, güncel sürümlerle tam uyumlu ve arayüz taşmaları giderilmiş gelişmiş Türkçe çeviri dosyasıdır.

---

##  Projenin Amacı ve Arka Planı

Mevcut resmi Türkçe çeviri dosyasının güncel KeePass sürümlerindeki yeni dizeleri kapsamaması, teknik terimlerdeki tutarsızlıklar ve uzun etiketlerden kaynaklanan arayüz (UI) kaymaları nedeniyle bu çalışma başlatılmıştır.

Sürece başlarken mevcut çevirinin sorumlusuyla iletişime geçilerek hazırlanan güncellemeler ve yapılan iyileştirmelerin detaylı dökümü paylaşılmış, geri bildirim talep edilmiştir. Ancak yanıt alınamaması üzerine, Türkçe KeePass kullanıcılarının güncel ve tutarlı bir arayüze erişebilmesi amacıyla bu depo oluşturulmuştur.

##  Odaklanılan Alanlar ve Yapılan İyileştirmeler

Çeviri sürecinde orijinal anlam korunarak Türk kullanıcılar için en doğal ve tutarlı yapıyı oluşturmak adına şu alanlara odaklanılmıştır:

* **Arayüz Genelinde Terminoloji Birliği:** Parola, arama, filtreleme ve yapılandırma metinlerinde yazılım genelinde tutarlılık sağlandı.
* **Parola ve Güvenlik Terminolojisi:** Kalite (*Quality*), karmaşıklık (*Complexity*), entropi (*Entropy*) ve ilgili güvenlik dizeleri/kavramları teknik doğruluğa göre gözden geçirildi.
* **Arama ve Filtreleme İyileştirmeleri:** Arama pencereleri ve filtreleme seçenekleri daha anlaşılır hale getirildi.
* **Doğal ve Doğru İfade Düzenlemeleri:** Türkçede yapay duran veya anlam kaymasına yol açan etiketler ve arayüz metinleri düzeltildi.
* **Arayüz Düzeni (UI Layout) Düzeltmeleri:** Çeviri metinlerinin uzun olması nedeniyle yanındaki kutucuklarla üst üste bindiği alanlar kısaltılarak görsel taşmalar giderildi.
* **Erişim Tuşları (Accelerator Keys) Kontrolü:** Menü ve pencerelerdeki klavye kısayol harfleri (`&`) çakışmaları önlenecek ve menü bütünlüğünü koruyacak şekilde düzenlendi.

### Örnek Terminoloji Değişiklikleri

| İngilizce (EN) | Mevcut Çeviri | Önerilen Çeviri |
| :--- | :--- | :--- |
| **Quality** | Karmaşıklık | **Kalite** |
| **Entropy** | Karmaşıklık | **Entropi** |
| **Options** | Ayarlar | **Seçenekler** |
| **Fatal Error** | Ölümcül hata | **Kritik hata** |
| **Generic CSV Importer** | Soysal CSV içe aktarımı | **Genel CSV içe aktarıcı** |
| **Build-in** | İçsel | **Yerleşik** |
| **Estimated quality:** | Parola karmaşıklığı | **Tahmini kalite** |
| **URL Override** | Adres değişikliği | **Adres geçersiz kılma** |
| **&URL override:** | &Değiştirilecek adres | **Geçersiz kılma a&dresi:** |
| **Filter** | Süzgeç | **Filtre** |
| **Placeholder** | Kod | **Yer tutucu** |
| **ID** | Kod | **Kimlik** |
| **Contains** | İçinde | **İçerir** |
| **Auto-Type Sequences** | *(Değişken)* | **Otomatik Yazma Dizileri** |
| **Entropy Collection** | *(Değişken)* | **Entropi Toplama** |

##  Kurulum

1. Bu deponun sağ tarafında yer alan **[Releases](../../releases)** bölümünden en güncel `Turkish.lngx` dosyasını indirin.
2. İndirdiğiniz `Turkish.lngx` dosyasını KeePass'ın kurulu olduğu dizindeki `Languages` klasörünün içine kopyalayın:
   * **Standart Kurulum:** `C:\Program Files\KeePass Password Safe 2\Languages`
   * **Taşınabilir (Portable) Sürüm:** KeePass ana klasörünüzdeki `Languages` dizini
3. KeePass'ı açın ve üst menüden **View** → **Change Language...** yolunu izleyin.
4. Listeden **Turkish (Türkçe)** seçeneğine tıklayın ve programı yeniden başlatma onayını verin.

##  Katkıda Bulunma ve Geri Bildirim

Çeviride gözünüze çarpan bir yazım hatası, arayüz taşması veya daha iyi olacağını düşündüğünüz bir terim önerisi varsa **Issues** sekmesinden bildirim açabilir veya doğrudan **Pull Request (PR)** gönderebilirsiniz.

##  Lisans ve Atıf

Bu çeviri çalışması, temel alınan önceki Türkçe yerelleştirme katkıları korunarak geliştirilmiştir. KeePass'ın açık kaynak lisansına (GPLv2) uygun olarak özgürce kullanılabilir ve dağıtılabilir.

---

##  English Summary

This repository provides an updated, refined, and fully compatible Turkish translation (`Turkish.lngx`) for **KeePass Password Safe 2.x**.

### Focus Areas & Key Improvements
* **Terminology Consistency:** Standardized password, search, filter, and configuration terminology across the entire UI.
* **Natural & Accurate Phrasing:** Corrected inaccurate or unnatural Turkish translations while preserving the original meaning.
* **Password Terminology Review:** Refined strings related to password quality, complexity, and entropy.
* **UI Layout Fixes:** Shortened overly long translated labels that overlapped adjacent controls.
* **Accelerator Keys & Menus:** Reviewed and corrected keyboard mnemonics (`&`) and overall menu consistency.

### Examples of Terminology Changes

| EN | Current | Proposed |
| :--- | :--- | :--- |
| `Quality` | Karmaşıklık | `Kalite` |
| `Entropy` | Karmaşıklık | `Entropi` |
| `Options` | Ayarlar | `Seçenekler` |
| `Fatal Error` | Ölümcül hata | `Kritik hata` |
| `Generic CSV Importer` | Soysal CSV içe aktarımı | `Genel CSV içe aktarıcı` |
| `Build-in` | İçsel | `Yerleşik` |
| `Estimated quality:` | Parola karmaşıklığı | `Tahmini kalite` |
| `URL Override` | Adres değişikliği | `Adres geçersiz kılma` |
| `&URL override:` | &Değiştirilecek adres | `Geçersiz kılma a&dresi:` |
| `Filter` | Süzgeç | `Filtre` |
| `Placeholder` | Kod | `Yer tutucu` |
| `ID` | Kod | `Kimlik` |
| `Contains` | İçinde | `İçerir` |

### Installation
1. Download the latest `Turkish.lngx` file from the **[Releases](../../releases)** page.
2. Place the file into the `Languages` folder inside your KeePass installation directory.
3. Open KeePass, navigate to **View → Change Language...**, select **Turkish**, and restart the application.

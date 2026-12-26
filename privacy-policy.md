---
layout: default
title: "Gizlilik Politikası"
permalink: /privacy-policy
---

<div class="lang-tr" markdown="1">

# Kuzucuk — Gizlilik Politikası

**Son güncelleme:** 26 Aralık 2026

**Sugar Studio** tarafından geliştirilen **Kuzucuk** uygulaması, isteğe bağlı gönüllü destek (uygulama içi satın alma) seçenekleri sunan ücretsiz bir hizmettir. Bu sayfa; Hizmetimizi kullanmaya karar veren ziyaretçileri, kişisel bilgilerin toplanması, kullanılması ve ifşa edilmesiyle ilgili politikalarımız hakkında bilgilendirmek amacıyla hazırlanmıştır.

---

## Bilgi Toplama ve Kullanımı

Kuzucuk "Yerel Öncelikli" (Offline-First) bir uygulamadır. Bebek adı, doğum tarihi ve sağlıkla ilgili kayıtlar (uyku, beslenme, bez, büyüme, aşı, ateş, vitamin) **yalnızca cihazınızda yerel olarak saklanır** ve geliştirici sunucularına iletilmez.

Uygulama kararlılığını ve deneyimini iyileştirmek amacıyla yalnızca sınırlı anonim teşhis/kullanım verileri, isteğe bağlı gönüllü destek satın alımı kayıtları ve sizin kendi isteğinizle gönderdiğiniz geri bildirim formları ilgili üçüncü taraf hizmetler üzerinden işlenebilir.

---

## Cihazınızda Saklanan Veriler

Kuzucuk, aşağıdaki verileri cihazınızda güvenli bir yerel veritabanı aracılığıyla saklar:

| Veri Türü | Amaç |
|-----------|------|
| Bebek profili (ad, doğum tarihi, cinsiyet) | Kişiselleştirme ve takip |
| Uyku oturumları (başlangıç/bitiş saatleri, süre) | Uyku düzeni analizi |
| Beslenme, bez, ateş ve vitamin kayıtları | Günlük bakım takibi |
| Büyüme ölçümleri (ağırlık, boy, baş çevresi) | Büyüme grafiği ve analizler |
| Aşı ve doktor kontrol kayıtları | Takvim ve hatırlatıcı takibi |
| Fotoğraf/video anıları ve Ses Stüdyosu kayıtları | Kişisel bebek albümü ve ninni/ses oynatma |
| Uygulama tercihleri ve ayarları | Uygulama kişiselleştirme |

Bu veriler **cihazınızda tutulur** ve reklam veya satış amacıyla hiçbir üçüncü tarafla paylaşılmaz.

---

## Mikrofon Erişimi

Kuzucuk, bebek telsizi (ağlama algılama) ve **Ses Stüdyosu** özellikleri için cihazınızın **mikrofonuna** erişim talep eder.
- **Bebek Telsizi:** Ses, cihazınızda gerçek zamanlı analiz edilir; **kaydedilmez veya harici olarak iletilmez**.
- **Ses Stüdyosu:** Yalnızca sizin açıkça kaydettiğiniz ninni/"şış" sesleri cihazınızın özel uygulama depolama alanında yerel `.m4a` dosyası olarak saklanır; harici sunucuya gönderilmez.

---

## Medya / Fotoğraf Erişimi

Kuzucuk, Anılar bölümüne fotoğraf ve video ekleyebilmeniz için cihazınızın **fotoğraf galerisine** (`READ_MEDIA_IMAGES`) erişim talep eder. Seçilen medya, uygulamanın özel depolama alanında yerel olarak saklanır.

---

## Bildirimler

Uygulama; beslenme/uyku pencereleri, aşı/kontrol tarihleri ve bakım hatırlatıcıları için **yerel bildirimler** kullanır.

---

## Uygulama İçi Satın Almalar

Kuzucuk, geliştirici ekibe isteğe bağlı gönüllü destek paketleri (*Bir Kahve Ismarla*, *Geliştirme Desteği*, *Altın Ebeveyn Desteği*) sunar. Satın almalar **Google Play Billing** (Android) ve **Apple StoreKit** (iOS) tarafından güvenli biçimde işlenir. Kart veya ödeme bilgilerinizi toplamıyor veya saklamıyoruz.

---

## Arka Plan Hizmetleri

Bebek telsizi, canlı uyku/beslenme sayacı ve arka plan kolik sesi oynatma özelliklerini sağlamak için uygulama, Android'in Ön Plan Hizmeti (Foreground Service) API'sini kullanır (`DATA_SYNC`, `MEDIA_PLAYBACK`, `MICROPHONE`).

---

## Günlük Veriler ve Üçüncü Taraf Hizmetler

Kuzucuk, aşağıdaki sınırlı üçüncü taraf hizmetleri kullanır. Tüm veri aktarımları şifreli (HTTPS/TLS) olarak gerçekleştirilir ve veriler reklam veya satış amacıyla **paylaşılmaz**:

1. **Firebase Crashlytics & Firebase Analytics (Google):** Uygulama çökmelerini teşhis etmek ve kararlılığı artırmak amacıyla anonim kilitlenme günlükleri, teşhis verileri ve temel uygulama etkileşim metrikleri toplanabilir. Reklam kimliği (`AD_ID`) izni kullanılmamaktadır.
2. **Google Play Billing / Apple StoreKit:** İsteğe bağlı gönüllü destek satın alımlarının doğrulanması ve satın alma geçmişi yönetimi için kullanılır.
3. **Formspree:** Yalnızca siz uygulama içi **Bize Ulaşın / Geri Bildirim** formunu doldurup gönderdiğinizde, yazdığınız mesaj ve isteğe bağlı e-posta adresiniz destek talebinize yanıt verebilmemiz amacıyla Formspree üzerinden bize iletilir.

---

## Güvenlik

Güveninize değer veriyoruz. Uygulama verileri cihazınızda yerel veritabanı (Room) ve güvenli anahtar deposu kullanılarak korunur. Harici iletimlerde aktarım sırasında şifreleme (TLS/HTTPS) uygulanır.

---

## Çocukların Gizliliği

Kuzucuk, **18 yaş ve üzeri ebeveynler ve bakıcılar** için tasarlanmıştır. Uygulama, **13 yaşın altındaki çocuklardan** bilerek kişisel olarak tanımlanabilir bilgi toplamaz.

---

## Veri Silme {#veri-silme}

**Kuzucuk (Sugar Studio)** uygulamasında kullanıcı hesabı oluşturulmaz. Verileriniz üzerinde tam kontrole sahipsiniz ve aşağıdaki adımlarla verilerinizi dilediğiniz zaman silebilirsiniz:

1. **Uygulama içi silme:** **Ayarlar → Tüm Verileri Sıfırla** seçeneğini kullanarak cihazınızdaki tüm bebek profillerini, takip kayıtlarını, ses kayıtlarını, anıları ve tercihleri anında ve kalıcı olarak silebilirsiniz.
2. **Uygulamayı kaldırma:** Kuzucuk uygulamasını cihazınızdan kaldırdığınızda tüm yerel veritabanı ve uygulama içi medya dosyaları cihazınızdan silinir.
3. **Geri bildirim mesajı silme talebi:** Gönüllü olarak gönderdiğiniz bir iletişim/geri bildirim mesajının veya e-posta adresinizin silinmesini istiyorsanız **`sugar.studio.tr@gmail.com`** adresine konu satırına **"Kuzucuk Veri Silme Talebi"** yazarak e-posta gönderebilirsiniz; talebiniz en geç 30 gün içinde işleme alınır.

**Silinen ve saklanan veriler:**
- **Silinenler:** Tüm yerel bebek/takip/anı/ses kayıtları (anında) ve e-posta ile talep ettiğiniz geri bildirim/iletişim kayıtları (en geç 30 gün içinde).
- **Saklanan/Otomatik temizlenenler:** Firebase Crashlytics/Analytics anonim teşhis ve kilitlenme kayıtları kişisel kimlik içermez ve Firebase saklama politikası uyarınca otomatik olarak temizlenir. Yasal muhasebe kapsamındaki mağaza satın alma kayıtları Google Play / Apple tarafından yönetilir.

---

## Bu Gizlilik Politikasındaki Değişiklikler

Gizlilik Politikamızı zaman zaman güncelleyebiliriz. Değişiklikler bu sayfanın üstündeki "Son güncelleme" tarihi güncellenerek duyurulacaktır.

---

## Bize Ulaşın

**E-posta:** sugar.studio.tr@gmail.com

</div>

<div class="lang-en" markdown="1">

# Kuzucuk — Privacy Policy

**Last updated:** December 26, 2026

**Kuzucuk**, developed by **Sugar Studio**, is a free service with optional voluntary supporter in-app purchases. This page informs visitors about our policies regarding the collection, use, and disclosure of personal information for those who decide to use our Service.

---

## Information Collection and Use

Kuzucuk is an offline-first app. Baby names, birth dates, and care records (sleep, feeding, diaper, growth, vaccination, fever, vitamins) are **stored locally on your device only** and are not transmitted to developer servers.

To maintain app stability and respond to user-initiated support requests, limited anonymous diagnostics/usage metrics, optional purchase history, and optional feedback form submissions may be processed via the third-party services listed below.

---

## Data Stored on Your Device

Kuzucuk stores the following data on your device through a secure local database:

| Data Type | Purpose |
|-----------|---------|
| Baby profile (name, birth date, gender) | Personalization and tracking |
| Sleep sessions (start/end times, duration) | Sleep pattern analysis |
| Feeding, diaper, fever, and vitamin records | Daily care tracking |
| Growth measurements (weight, height, head circumference) | Growth chart and analytics |
| Vaccine and checkup records | Schedule and reminder tracking |
| Photo/video memories and Voice Studio recordings | Personal baby album and audio playback |
| App preferences and settings | App personalization |

This data **stays on your device** and is never shared for advertising or sold to third parties.

---

## Microphone Access

Kuzucuk requests access to your device's **microphone** for the baby monitor (cry detection) and **Voice Studio** features.
- **Baby Monitor:** Audio is analyzed in real time on your device and is **never recorded or transmitted externally**.
- **Voice Studio:** Only lullaby/"shush" clips you explicitly record are saved locally as `.m4a` files inside the app's private storage; they are never uploaded.

---

## Media / Photo Access

Kuzucuk requests access to your device's **photo gallery** (`READ_MEDIA_IMAGES`) so you can add photos and videos to the Memories section. Selected media is stored locally in the app's private storage.

---

## Notifications

The app uses **local notifications** for feeding/sleep windows, vaccination/checkup reminders, and care tips.

---

## In-App Purchases

Kuzucuk offers optional voluntary supporter tip packages (*Buy a Coffee*, *Development Support*, *Golden Parent Support*). Purchases are securely processed by **Google Play Billing** (Android) and **Apple StoreKit** (iOS). We do not collect or store your payment card information.

---

## Background Services

To enable the baby monitor, live sleep/feeding timers, and background soothing sound playback, the app uses Android's Foreground Service API (`DATA_SYNC`, `MEDIA_PLAYBACK`, `MICROPHONE`).

---

## Log Data and Third-Party Services

Kuzucuk uses the following limited third-party services. All transmissions are encrypted in transit (HTTPS/TLS), and data is **not** shared for advertising or sold:

1. **Firebase Crashlytics & Firebase Analytics (Google):** Collects anonymous crash logs, diagnostics, and basic app interaction metrics to fix bugs and improve reliability. Advertising ID (`AD_ID`) permission is removed.
2. **Google Play Billing / Apple StoreKit:** Used to process and verify optional voluntary supporter purchases and purchase history.
3. **Formspree:** Only when you voluntarily submit the in-app **Contact / Feedback** form, your message and optional email address are delivered to us via Formspree so we can respond.

---

## Security

We value your trust. Local app data is stored in Android's Room database and platform secure storage. External transmissions use TLS/HTTPS encryption in transit.

---

## Children's Privacy

Kuzucuk is designed for **parents and caregivers aged 18+**. The app does not knowingly collect personally identifiable information from **children under 13**.

---

## Data Deletion {#data-deletion}

**Kuzucuk (Sugar Studio)** does not create user accounts. You retain full control over your data:

1. **In-app deletion:** Open **Settings → Reset All Data** to immediately and permanently remove all local baby profiles, logs, voice recordings, memories, and preferences.
2. **Uninstalling the app:** Removing Kuzucuk deletes the local database and all app-private media from your device.
3. **Feedback deletion request:** To request deletion of a voluntarily submitted feedback message or email address, email **`sugar.studio.tr@gmail.com`** with the subject **"Kuzucuk Data Deletion Request"**. Requests are processed within 30 days.

**Deleted vs. retained data:**
- **Deleted:** All local baby/tracking/memory/audio records (immediately) and requested feedback/contact submissions (within 30 days).
- **Auto-purged / store-managed:** Anonymous Firebase Crashlytics/Analytics telemetry contains no personal identifiers and expires under Firebase retention schedules. Purchase records required for accounting are managed by Google Play / Apple.

---

## Changes to This Policy

We may update our Privacy Policy from time to time. Changes will be announced by updating the "Last updated" date at the top of this page.

---

## Contact Us

**Email:** sugar.studio.tr@gmail.com

</div>

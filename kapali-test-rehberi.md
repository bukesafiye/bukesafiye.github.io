---
layout: default
title: Google Play kapalı test nasıl yapılır? / How to run a Google Play closed test
description: Google Play kapalı testi adım adım — 12 test kullanıcısı / 14 gün kuralı, kanal kurulumu, test linki, üretime erişim başvurusu ve sık yapılan hatalar. — A step-by-step guide to Google Play closed testing, the 12 testers / 14 days rule and applying for production access.
permalink: /kapali-test-rehberi/
back: /
back_tr: Ana sayfa
back_en: Home
---
<div class="tr" markdown="1">
# Google Play kapalı test nasıl yapılır?

*Son güncelleme: 1 Aralık 2026 · Bu rehberi, kendi oyunlarımızı Google Play'e çıkarırken öğrendiklerimizle yazdık. Google koşulları zaman zaman değiştirir; her zaman Play Console'da gördüğün koşul geçerlidir.*

Uygulamanı Google Play'de herkese açmadan önce gerçek kişilere denetmenin yolu **kapalı test**. Yeni açılan kişisel geliştirici hesapları için bu bir seçenek değil, zorunluluk: kapalı testi tamamlamadan "Üretim" kanalına, yani mağazaya çıkamazsın.

## Kural ne?

- **Kimin için:** 13 Kasım 2023'ten sonra açılmış **kişisel** (bireysel) Google Play geliştirici hesapları. Kuruluş (şirket) hesapları bu kurala tabi değil.
- **Ne isteniyor:** En az **12 test kullanıcısı**, kapalı teste katılmış olarak **14 gün kesintisiz** kalmalı.
- **Sonra:** Play Console'dan **üretime erişim başvurusu** yapılır; Google birkaç gün içinde inceleyip onaylar ya da daha fazla test ister.

Sayılan şey "uygulamayı açan" kişi değil, **teste katılmış (opt-in) ve katılımını sürdüren** Google hesabıdır. Bir kişi 10. günde testten çıkarsa onun sayacı sıfırlanır.

## 1. Hazırlık: uygulamayı Play Console'da oluştur

1. [Play Console](https://play.google.com/console)'da **Uygulama oluştur**'a bas; ad, dil, uygulama mı oyun mu, ücretsiz mi ücretli mi seç.
2. **Kontrol paneli**'ndeki "Uygulamanızı ayarlayın" görevlerini bitir. Kapalı testi incelemeye gönderebilmek için bunlar gerekir:
   - **Gizlilik politikası** adresi (herkese açık bir web sayfası olmalı)
   - **Uygulama erişimi** (giriş gerekiyorsa test hesabı)
   - **Reklamlar** beyanı (uygulamada reklam var mı)
   - **İçerik derecelendirmesi** anketi
   - **Hedef kitle** (yaş grupları)
   - **Veri güvenliği** formu (hangi veriler toplanıyor, paylaşılıyor mu)
3. **Ana mağaza girişi**: kısa ve uzun açıklama, simge (512×512), öne çıkan görsel (1024×500) ve en az 2 ekran görüntüsü.

İpucu: Veri güvenliği formu ve gizlilik politikası, uygulamanın **gerçekten** yaptığıyla birebir uyuşmalı. Bir reklam ya da analiz kütüphanesi ekleyip beyan etmezsen inceleme reddedilebilir.

## 2. Kapalı test kanalını kur

1. Sol menüde **Test et ve yayınla → Test → Kapalı test**'e git. Hazır gelen **Alpha** kanalını kullanabilir ya da yeni kanal oluşturabilirsin.
2. **Ülkeler/bölgeler**: Test kullanıcılarının bulunduğu ülkeleri seç. Seçmediğin ülkedeki kişi uygulamayı göremez.
3. **Test kullanıcıları**: İki yol var:
   - **E-posta listesi**: Test kullanıcılarının Google hesabı (Gmail) adreslerini tek tek eklersin.
   - **Google Grubu**: Bir Google Grubu açıp adresini eklersin; gruba katılan herkes test kullanıcısı olur. Çok kişiyle uğraşırken daha pratik.
4. **Geri bildirim adresi**: Test kullanıcılarının sana ulaşacağı bir e-posta ya da sayfa yaz.

## 3. Sürümü yükle ve incelemeye gönder

1. Kanalda **Yeni sürüm oluştur**'a bas ve uygulamanı **AAB** (Android App Bundle) olarak yükle.
2. Sürüm notlarını yaz, kaydet, **İncelemeye gönder**.
3. İlk inceleme genelde birkaç saat ile birkaç gün sürer. Onaylanmadan katılım linki çalışmaz.

## 4. Test kullanıcılarını davet et

İnceleme onaylanınca kanal sayfasında bir **katılım linki** çıkar (`https://play.google.com/apps/testing/<paket-adı>` biçiminde). Bu linki test kullanıcılarına gönder. Onlar:

1. Linki, **listeye eklenen Google hesabıyla** açar ve **Test kullanıcısı ol**'a basar.
2. Aynı sayfadaki **Google Play'den indir** bağlantısıyla uygulamayı kurar.

Uygulamayı kurmak tek başına yetmez; sayılan şey linkten **katılmış** olmak. Telefonda birden fazla Google hesabı varsa Play Store'un o hesapta açık olması gerekir.

## 5. 14 günü doldur

- Play Console kontrol panelinde kaç kişinin katıldığını ve kaç gündür katılımcı olduğunu gösteren bir sayaç çıkar.
- **12 yerine 15–20 kişiyle başla.** Birkaç kişi mutlaka testten çıkar ya da hesabını değiştirir.
- Test süresince **güncelleme yayınlamak serbest** ve hatta iyi bir işaret: Google, test kullanıcılarından gelen geri bildirimle uygulamayı geliştirdiğini görmek ister.
- Test kullanıcılarına uygulamayı gerçekten açıp denemelerini, varsa sorunları yazmalarını rica et. Başvuruda bunu soracaklar.

## 6. Üretime erişim başvurusu

14 gün dolunca kontrol panelinde **Üretim erişimi için başvur** düğmesi açılır. Formda şunlara benzer sorular gelir:

- Test kullanıcılarını nasıl buldun?
- Test ne kadar kolaydı, hangi geri bildirimleri aldın?
- Bu geri bildirimlere göre uygulamada neyi değiştirdin?
- Uygulama kimin için, ne işe yarıyor? Üretime hazır olduğunu neden düşünüyorsun?

Kısa ama somut cevaplar yaz ("Kontroller zor bulundu, dokunma alanlarını büyüttük" gibi). Google genelde **7 gün içinde** cevap verir. Reddedilirse genelde "daha fazla test" ister; testi sürdürüp yeniden başvurabilirsin.

## Sık yapılan hatalar

- **Dahili test (internal testing) sayılmaz.** Kural yalnızca **kapalı test** kanalı için geçerli.
- **Yanlış Google hesabı**: Test kullanıcısı listede olmayan bir hesapla linki açarsa "uygulama bulunamadı" görür.
- **Testten çıkmak**: Testten ayrılan kişinin 14 günü sıfırlanır; uygulamayı silmek ise katılımı bitirmez.
- **Ülke seçilmemiş**: Test kullanıcısının ülkesi kanalda seçili değilse uygulamayı göremez.
- **Sürüm hâlâ incelemede**: Link, ilk sürüm onaylanana kadar çalışmaz.
- **Sahte katılımlar**: Para karşılığı satılan "12 test kullanıcısı" paketleri risklidir; Google etkileşimi olmayan testleri fark edip başvuruyu reddedebilir.

## Test kullanıcısı nereden bulunur?

- Arkadaşlar, aile, oyuncu toplulukları ve sosyal medya.
- **[Tester Kulübü](/testerkulubu/)**: Geliştiricilerin birbirinin uygulamasını ücretsiz test ettiği topluluğumuz. Sen başkalarını test edersin, onlar da seni.
- Bizim oyunlarımızı test etmek istersen: [Test rehberi](/test/).

<p class="contact-line">Soru ve öneri: <a href="mailto:bukesafiye@gmail.com">bukesafiye@gmail.com</a></p>
</div>

<div class="en" markdown="1">
# How to run a Google Play closed test

*Last updated: 1 December 2026 · We wrote this guide from what we learned releasing our own games on Google Play. Google changes the requirements from time to time; what Play Console shows you always wins.*

A **closed test** is how you get real people to try your app before it goes public on Google Play. For new personal developer accounts it isn't optional: you can't reach the "Production" track, the actual store, until you complete one.

## What's the rule?

- **Who:** **personal** Google Play developer accounts created after 13 November 2023. Organisation (company) accounts are exempt.
- **What:** at least **12 testers** must stay opted in to your closed test for **14 days in a row**.
- **Then:** you apply for **production access** in Play Console; Google reviews it within a few days and either approves or asks for more testing.

What counts is not people who opened the app but Google accounts that **opted in and stayed opted in**. If someone leaves the test on day 10, their count starts over.

## 1. Preparation: create the app in Play Console

1. In [Play Console](https://play.google.com/console), tap **Create app**; choose the name, language, app or game, free or paid.
2. Finish the "Set up your app" tasks on the **Dashboard**. They're needed before you can send a closed test for review:
   - **Privacy policy** URL (a public web page)
   - **App access** (a test account if sign-in is required)
   - **Ads** declaration (does the app show ads)
   - **Content rating** questionnaire
   - **Target audience** (age groups)
   - **Data safety** form (what data is collected or shared)
3. **Main store listing**: short and full description, icon (512×512), feature graphic (1024×500) and at least 2 screenshots.

Tip: the Data safety form and privacy policy must match what the app **really** does. Add an ads or analytics library without declaring it and review can fail.

## 2. Set up the closed testing track

1. Go to **Test and release → Testing → Closed testing**. You can use the default **Alpha** track or create a new one.
2. **Countries/regions**: pick the countries your testers are in. People elsewhere won't see the app.
3. **Testers**, two ways:
   - **Email list**: add your testers' Google account (Gmail) addresses one by one.
   - **Google Group**: create a Google Group and add its address; everyone who joins the group becomes a tester. Easier with many people.
4. **Feedback URL or email**: where testers can reach you.

## 3. Upload a release and send it for review

1. On the track, tap **Create new release** and upload your app as an **AAB** (Android App Bundle).
2. Add release notes, save, then **Send for review**.
3. The first review usually takes a few hours to a few days. The opt-in link doesn't work until it's approved.

## 4. Invite your testers

Once approved, the track shows an **opt-in link** (`https://play.google.com/apps/testing/<package-name>`). Send it to your testers. They:

1. Open the link **with the Google account you listed** and tap **Become a tester**.
2. Install the app with the **Download it on Google Play** link on the same page.

Installing alone isn't enough; what counts is having **opted in** through the link. If the phone has several Google accounts, the Play Store must be on that account.

## 5. Get through the 14 days

- The Play Console dashboard shows how many testers have opted in and for how many days.
- **Start with 15–20 people, not 12.** Someone always drops out or switches accounts.
- **Shipping updates during the test is fine**, and even a good sign: Google wants to see you improving the app based on tester feedback.
- Ask testers to actually open and try the app and tell you about problems. The application asks about this.

## 6. Apply for production access

After 14 days an **Apply for production** button appears on the dashboard. Expect questions like:

- How did you recruit testers?
- How easy was testing, and what feedback did you get?
- What did you change based on that feedback?
- Who is the app for and what does it do? Why do you think it's ready for production?

Keep answers short but concrete ("Testers found the controls hard, so we made the touch areas bigger"). Google usually replies **within 7 days**. If it's rejected, it typically asks for more testing; keep the test running and apply again.

## Common mistakes

- **Internal testing doesn't count.** The rule only applies to the **closed testing** track.
- **Wrong Google account**: a tester opening the link with an unlisted account sees "app not found".
- **Leaving the test**: a tester who leaves restarts their 14 days; uninstalling the app does not end their opt-in.
- **Country not selected**: if the tester's country isn't on the track, they can't see the app.
- **Release still in review**: the link won't work until the first release is approved.
- **Fake testers**: paid "12 testers" packages are risky; Google can spot tests with no real engagement and reject the application.

## Where to find testers

- Friends, family, gaming communities and social media.
- **[Tester Kulübü](/testerkulubu/)**: our community where developers test each other's apps for free. You test theirs, they test yours.
- Want to test our games? See the [Testing guide](/test/).

<p class="contact-line">Questions and suggestions: <a href="mailto:bukesafiye@gmail.com">bukesafiye@gmail.com</a></p>
</div>

{% include ad.html inline=true %}

---
layout: game
game: kafamatik
title: Kafamatik
description: "Kafamatik: brain games in one app. Matchstick Master, Balloon Puzzle, Safe Cracker, Pattern Train, Neighbourhood Detective, Pipe Master, Bridges, Lights Out, Loop, Magnets, Spot the Difference, Find the Shadow, Shape Memory, Roll the Cube, Queen's Peace, Word Crossing and Step Up. Plays offline, in Turkish and English."
lead:
  tr: "Kafamatik birbirinden farklı zekâ oyunlarını tek uygulamada toplar. Kibritleri taşıyarak eşitlikleri düzelt, dedektif defterinle mahallenin gizemlerini çöz, boruları döndürüp suyu akıt, adaları köprülerle bağla, ipuçlarıyla kasanın şifresini bul, vezirleri barıştır, gizli kelimeleri bul ve basamakları tırman. Her gün yeni bir bulmaca, yıldızlar ve rozetler seni bekliyor."
  en: "Kafamatik puts all kinds of brain games in one app. Move matchsticks to fix equations, solve neighbourhood mysteries with your detective's notebook, turn the pipes to let the water flow, bridge the islands and follow the clues to crack the safe, make peace among the queens, find hidden words and climb the ladder. A new puzzle every day, stars and badges."
chips:
  - { tr: "Bulmaca", en: "Puzzle" }
  - { tr: "13+ yaş", en: "Ages 13+" }
  - { tr: "Çevrimdışı", en: "Offline" }
  - { tr: "TR · EN", en: "TR · EN" }
# Store links go in _data/games.yml (google_play: https://play.google.com/store/apps/details?id=com.mirogames.kafamatik, app_store: ...)
features_title: { tr: "Klasik oyunlar", en: "The classics" }
features:
  - title: { tr: "Mahalle Dedektifi", en: "Neighbourhood Detective" }
    text: { tr: "Yeni! Kim, nerede, elinde ne vardı? İpuçlarını dedektif defterinde birleştir ve suçluyu bul. 20 vaka.", en: "New! Who was where, holding what? Connect the clues in your detective's notebook and find the culprit. 20 cases." }
  - title: { tr: "Kibrit Ustası", en: "Matchstick Master" }
    text: { tr: "Kibriti sürükle ya da önce kibrite sonra boş yere dokun. Eşitliği düzelt, kare bulmacalarını çöz. 19 bölüm.", en: "Drag a match, or tap it and then an empty spot. Fix the equation and solve square puzzles. 19 levels." }
  - title: { tr: "Balon Bulmaca", en: "Balloon Puzzle" }
    text: { tr: "Sayıları sırayla, tersten, çiftleri ya da 40'tan 60'a patlat; hafıza, renk ve işlem balonları da var. Balonları renkli ya da renksiz seç. 19 bölüm.", en: "Pop numbers in order, backwards, evens only or from 40 to 60, plus memory, colour and maths balloons, in colourful or plain style. 19 levels." }
  - title: { tr: "Şifre Kasası", en: "Safe Cracker" }
    text: { tr: "3'ten 7 haneye 25 kasa. “Son rakam çift” gibi ipuçlarını birleştir ve kasayı aç.", en: "25 safes from 3 to 7 digits. Combine clues like “The last digit is even” and open the safe." }
  - title: { tr: "Desen Treni", en: "Pattern Train" }
    text: { tr: "Trendeki resimler sırayla tekrar ediyor. ❓ vagona hangi resim gelir? Yazı yok, yalnızca resimler.", en: "The pictures on the train repeat in order. Which one goes in the ❓ wagon? No text, just pictures." }
  - title: { tr: "Günün Bulmacası, sade tasarım", en: "Daily puzzle, simple design" }
    text: { tr: "Her gün yeni bir bulmaca, seri, yıldızlar ve rozetler. Her oyunun ilk bölümünde adım adım anlatım. Oynamak için internet gerekmez; Android'de isteğe bağlı ödüllü reklamlar, Yıldız Dükkânı ve Play Oyunlar ile bulut kayıt ve başarımlar. Karanlık mod ve büyük dokunma alanları.", en: "A new puzzle every day, streaks, stars and badges. A step-by-step guide in the first level of every game. No internet needed to play; on Android there are optional rewarded ads, a Star Shop, and Play Games cloud save and achievements. Dark mode and big touch targets." }
# Every game in the app, in home-screen order (www/js/app.js HOME_FIRST) (icons: assets/img/kafamatik/<id>.webp, copied from the game's www/assets/icons/)
mini_games_title: { tr: "Oyunlar", en: "Games" }
mini_games_note:
  tr: "Kafamatik'teki tüm zekâ oyunları tek yerde. Her biri kolaydan uzmana bölümlerle, internet gerekmeden oynanır."
  en: "Every brain game in Kafamatik in one place. Each has levels from easy to expert and plays without internet."
mini_games:
  - icon: /assets/img/kafamatik/peace.webp
    name: { tr: "Vezir Barışı", en: "Queen's Peace" }
    text: { tr: "Kimse kimseyi görmesin: hayvanları, vezirleri ve fenerleri birbirini görmeyecek şekilde yerleştir. Sekiz farklı bulmaca türü.", en: "Nobody may see anybody: place animals, queens and lighthouses so none sees another. Eight different kinds of puzzle." }
  - icon: /assets/img/kafamatik/match.webp
    name: { tr: "Kibrit Ustası", en: "Matchstick Master" }
    text: { tr: "Kibriti sürükle ya da önce kibrite sonra boş yere dokun. Eşitliği düzelt, kare bulmacalarını çöz.", en: "Drag a match, or tap it and then an empty spot. Fix the equation and solve square puzzles." }
  - icon: /assets/img/kafamatik/detective.webp
    name: { tr: "Mahalle Dedektifi", en: "Neighbourhood Detective" }
    text: { tr: "Kim, nerede, elinde ne vardı? İpuçlarını dedektif defterinde birleştir ve suçluyu bul.", en: "Who was where, holding what? Connect the clues in your detective’s notebook and find the culprit." }
  - icon: /assets/img/kafamatik/cube.webp
    name: { tr: "Küp Yuvarla", en: "Roll the Cube" }
    text: { tr: "Küpü ★ karesine, doğru renkli yüzü altta olacak şekilde yuvarla.", en: "Roll the cube onto the ★ tile with the right coloured face down." }
  - icon: /assets/img/kafamatik/pipe.webp
    name: { tr: "Boru Ustası", en: "Pipe Master" }
    text: { tr: "Boruya dokun, 90° dönsün. Su her boruya ulaşsın, hiçbir uç açıkta kalmasın.", en: "Tap a pipe to turn it 90°. Get water to every pipe and leave no open end." }
  - icon: /assets/img/kafamatik/bridges.webp
    name: { tr: "Köprüler", en: "Bridges" }
    text: { tr: "Her adaya üzerindeki sayı kadar köprü kur. Köprüler kesişmez, tüm adalar tek ağda birleşir.", en: "Give every island as many bridges as its number. Bridges never cross and all islands join one network." }
  - icon: /assets/img/kafamatik/safe.webp
    name: { tr: "Şifre Kasası", en: "Safe Cracker" }
    text: { tr: "“Son rakam çift” gibi ipuçlarını birleştir ve kasanın şifresini bul.", en: "Combine clues like “The last digit is even” and crack the safe’s code." }
  - icon: /assets/img/kafamatik/balloon.webp
    name: { tr: "Balon Bulmaca", en: "Balloon Puzzle" }
    text: { tr: "Sayıları sırayla, tersten ya da yalnızca çiftleri patlat; hafıza, renk ve işlem balonları da var.", en: "Pop numbers in order, backwards or evens only, plus memory, colour and maths balloons." }
  - icon: /assets/img/kafamatik/lights.webp
    name: { tr: "Işıkları Söndür", en: "Lights Out" }
    text: { tr: "Bir lambaya dokun: kendisi ve dört komşusu yanar ya da söner. Hepsini söndür.", en: "Tap a lamp: it and its four neighbours flip on or off. Switch them all off." }
  - icon: /assets/img/kafamatik/loop.webp
    name: { tr: "Halka", en: "Loop" }
    text: { tr: "Noktaları birleştirip tek bir kapalı halka çiz. Sayılar, kutunun kaç kenarından geçtiğini söyler.", en: "Join the dots into one closed loop. Each number tells how many of its box’s sides the loop uses." }
  - icon: /assets/img/kafamatik/magnets.webp
    name: { tr: "Mıknatıslar", en: "Magnets" }
    text: { tr: "Parçalara + ve − kutupları yerleştir. Aynı kutuplar yan yana gelemez, kenardaki sayılara uy.", en: "Place + and − poles on the pieces. Like poles never touch, and the edge numbers must match." }
  - icon: /assets/img/kafamatik/diff.webp
    name: { tr: "Farkı Bul", en: "Spot the Difference" }
    text: { tr: "Ege'den el çizimi iki resim. Aradaki farkları bul ve dokun.", en: "Two hand-painted Aegean scenes. Find what changed and tap it." }
  - icon: /assets/img/kafamatik/shadow.webp
    name: { tr: "Gölgeyi Bul", en: "Find the Shadow" }
    text: { tr: "Bu nesnenin gölgesi hangisi? Benzer siluetler arasından doğrusunu seç.", en: "Which shadow belongs to this object? Pick the right one among lookalikes." }
  - icon: /assets/img/kafamatik/shapemem.webp
    name: { tr: "Şekil Hafızası", en: "Shape Memory" }
    text: { tr: "Parçaları sürükle, döndür ve silüeti taşırmadan doldur. Zor bölümlerde şekil kaybolur, hafızandan kur.", en: "Drag and turn the pieces to fill the silhouette exactly. In hard levels the shape fades: build it from memory." }
  - icon: /assets/img/kafamatik/words.webp
    name: { tr: "Kelime Kavşağı", en: "Word Crossing" }
    text: { tr: "Tahtada kesişen gizli kelimeleri bul. Istakadan harf koyarak tahmin et ya da harfleri takaslayıp yerine oturt.", en: "Find the hidden crossing words on the board. Guess with tiles from your rack, or swap letters into place." }
  - icon: /assets/img/kafamatik/ladder.webp
    name: { tr: "Terfi", en: "Step Up" }
    text: { tr: "Her durakta bir kart seç ve basamakları tırman: kervanla altın topla, meslekte ün kazan, sarayda yüksel.", en: "Pick a card at every stop and climb: gather gold on the caravan road, fame in a trade, favour at the palace." }
  - icon: /assets/img/kafamatik/pattern.webp
    name: { tr: "Desen Treni", en: "Pattern Train" }
    text: { tr: "Trendeki resimler sırayla tekrar ediyor. ❓ vagona hangi resim gelir? Yazı yok, yalnızca resimler.", en: "The pictures on the train repeat in order. Which one goes in the ❓ wagon? No text, just pictures." }
# assets/img/shots/kafamatik-tr-01.jpg ... kafamatik-en-18.jpg (540x960); the first is shown in the phone frame.
# 07-18 were taken from the web build (www/) at 360x640 @1.5x, dark theme, level 3 of each game.
shots: ["01", "02", "03", "04", "05", "06", "07", "08", "09", "10", "11", "12", "13", "14", "15", "16", "17", "18"]
# Alt text per screenshot, same order as shots
shot_alts:
  - { tr: "Kafamatik ana ekranı ve oyunlar", en: "Kafamatik home screen and games" }
  - { tr: "Boru Ustası boru bulmacası", en: "Pipe Master pipe puzzle" }
  - { tr: "Köprüler ada bulmacası", en: "Bridges island puzzle" }
  - { tr: "Mahalle Dedektifi dedektif defteri", en: "Neighbourhood Detective notebook" }
  - { tr: "Işıkları Söndür lamba bulmacası", en: "Lights Out lamp puzzle" }
  - { tr: "Halka sayı ve çizgi bulmacası", en: "Loop number and line puzzle" }
  - { tr: "Kibrit Ustası matematik bulmacası", en: "Matchstick Master maths puzzle" }
  - { tr: "Balon Bulmaca çift sayılar", en: "Balloon Puzzle even numbers" }
  - { tr: "Şifre Kasası ipuçları ve tuş takımı", en: "Safe Cracker clues and keypad" }
  - { tr: "Desen Treni eksik vagon", en: "Pattern Train missing wagon" }
  - { tr: "Mıknatıslar kutup bulmacası", en: "Magnets pole puzzle" }
  - { tr: "Farkı Bul Ege resimleri", en: "Spot the Difference Aegean pictures" }
  - { tr: "Gölgeyi Bul silüet eşleştirme", en: "Find the Shadow silhouette match" }
  - { tr: "Şekil Hafızası parça bulmacası", en: "Shape Memory piece puzzle" }
  - { tr: "Küp Yuvarla renkli küp bulmacası", en: "Roll the Cube coloured cube puzzle" }
  - { tr: "Vezir Barışı hayvan yerleştirme bulmacası", en: "Queen's Peace animal placing puzzle" }
  - { tr: "Kelime Kavşağı kesişen kelimeler", en: "Word Crossing crossing words" }
  - { tr: "Terfi kervan yolu kartları", en: "Step Up caravan road cards" }
data_note: { tr: "İlerleme cihazında saklanır; Android'de isteğe bağlı reklam", en: "Progress is stored on your device; optional ads on Android" }
genre: { tr: "Bulmaca · Zekâ · Mantık", en: "Puzzle · Brain · Logic" }
age: { tr: "13+", en: "13+" }
quote: { tr: "Kafana güveniyor musun?", en: "Do you trust your brain?" }
---

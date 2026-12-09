# HyperSynth 4D

Sesle ve ışıkla oynanan kozmik enstrüman. Işıklı pedlere ve tuşlara basınca derin uzay melodileri, siberpunk baslar, kristal tınılar ve ritimler çalar; bastığın her nota karşıdaki 3B evreni büker, patlatır ya da dalgalandırır. Müzik bilgisi gerekmez: tuşlar gama kilitlidir, yanlış nota çıkmaz.

**Canlı:** https://erenciracioglu-dotcom.github.io/hypersynth-4d/

![Dört dünya: Fraktal Katedral, Cıva Küreleri, 4B Kristal Tünel, Kutup Fırtınası](worlds.jpg)

## Neler var

- **Dört dünya:** biçimi ve rengi müzikle değişen sonsuz fraktal katedral (nef, kabarcık ve kafes biçimleri, yedi renk teması, üç boyutlu uçuş), sıfır yerçekiminde birleşip ayrılan cıva küreleri, dönen hiperküp kesitlerinden oluşan 4B neon kristal tünel ve kozmik kutup ışığı fırtınası. Tek dokunuşla geçilir.
- **Dört enstrüman:** Uzay (akorlar ve uzun sesler), Bas, Kristal (çan ve arpejler), Ritim (davullar). Her birinde 8 ped ve 10 tuş var. Evrenin kendisine dokunup parmağını gezdirmek de süzülen bir ses çalar.
- **Kendi sesin ya da müziğin:** Mikrofonu aç ya da "Şarkı aç" ile cihazından bir ses dosyası seç; evren sesin ve ritmin ile dans eder.
- **Hazır atmosferler:** Gece Yarısı Uzay İstasyonu, Derin Meditasyon, Neon Rave 2099. Kendi kendine çalar, üstüne sen de çalabilirsin. "Yaslan" paneli gizler.
- **Klip kaydı:** Görüntü ve sesi en fazla 3 dakikalık video olarak kaydeder. Mikrofon sesi kayda girmez; enstrümanlar ve açtığın şarkı girer.

![Arayüz](screenshot.jpg)

## Klavye

| Tuş | Ne yapar |
| --- | --- |
| Q W E R / A S D F | Pedler |
| Z X C V B N M ve yanındaki üç tuş | Tuşlar (kalından inceye) |
| 1 2 3 4 | Dünya değiştir |
| Esc | Gizlenen paneli geri getir |

## Nasıl çalışır

Tek bir `index.html`; sunucu, derleme ya da kitaplık yok. Görüntü WebGL parça gölgelendiricilerinde ışın yürütme ile çizilir, sesler Web Audio ile anında üretilir. Ses analizinden gelen bas, orta ve tiz seviyeleri ile basılan notalar gölgelendiricilere aktarılır. Kare hızı düşerse çözünürlük kendiliğinden azalır.

Mikrofon için tarayıcı izin ister. Dosyayı indirip çift tıklayarak da çalıştırabilirsin.

## English

A cosmic audio-visual instrument that runs in the browser. Glowing pads and keys play deep-space chords, cyberpunk bass, crystal bells and drums, and every note bends, bursts or ripples a raymarched 3D world: an endless fractal cathedral that keeps changing shape and colour, merging mercury spheres in zero gravity, a 4D neon crystal tunnel made of rotating hypercube slices, and a cosmic aurora storm. The keys are scale-locked, so nothing sounds wrong. You can also let the worlds dance to your microphone or to a song file, lean back with three self-playing atmospheres, and record a video clip of what you make.

One HTML file, no dependencies. Built with Claude.

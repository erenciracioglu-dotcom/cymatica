# CYMATICA

Make music by placing glowing crystals around instrument "hearts". Each heart sends out a ring once per loop, and whatever the ring touches plays. Distance from the heart is time, height around it is pitch, left and right is stereo. Underneath, a GPU sand plate settles into the patterns of the notes you hear.

**Open it: https://erenciracioglu-dotcom.github.io/cymatica/**

![CYMATICA](docs/screenshot.webp)

## What you can do

- **Compose by placing crystals:** a circle of crystals is a chord, a spiral is an arpeggio, a ray is a rhythm. 16 instruments and drum kits, including Turkish makam scales in exact 53-comma tuning, gamelan, tanbur and ney.
- **Shape the loops:** ring speed (½× to 2×), direction, ratchets, probability, glide, symmetry painting and pattern generators.
- **Walking crystals:** turn on **Crystal Brush → Walk** in an instrument's panel and click a crystal. Every loop it moves one note along its own ring, up one side and down the other (click again to reverse, again to stop). With **Follow chords** on it steps only from chord tone to chord tone. **Motion → Walk** sets every 1, 2 or 4 loops.
- **Build a song:** capture up to 8 scenes, arrange them, and play the arrangement in Song Mode.
- **Export:** WAV, stems (one WAV per instrument in a ZIP), MIDI and video. Every export contains exactly what you heard live.
- **Perform:** Perform mode gives big pads for tablets with multitouch, plus MIDI keyboard input and MIDI clock sync with a DAW.
- **Watch:** 3D cinema views (relief landscape, horizon, top-down, kaleidoscope) and four sand physics modes.

![3D relief view](docs/relief.webp)

## Notes

- It is a single HTML file with no server and no outside requests. It works offline and autosaves in your browser. To move a song to another device, use **File → Share link** or save it as a file.
- Best in Chrome or Edge, on a computer or an Android tablet. Safari and Firefox should work but have not been tested. Safari has no Web MIDI, so the MIDI features are unavailable there.
- On a computer it opens on **Eco**, the lightest setting, so it runs smoothly on any machine. For more detail open **File → Performance** and pick Light, Balanced, High or Ultra, or **Auto** to let it adjust to your graphics card. Your choice is remembered. Phones and tablets start on a light setting with Auto on. Adding `?tier=high` (or any level) to the address forces that level for one visit.
- If the sound crackles or breaks up on a busy computer, open **File → Audio buffer** and pick **Stable**: it gives the sound card a buffer twice as long (about 10 ms more delay). The app also offers this itself if it notices dropouts.
- Phones work, but a tablet or a computer is more comfortable.

## Türkçe

Parlayan "kalplerin" etrafına kristaller yerleştirerek müzik yapın. Her kalp her döngüde bir halka gönderir; halkanın değdiği her kristal çalar. Kalbe uzaklık zamanı, kalbin etrafındaki yükseklik perdeyi, sağ ve sol da stereo konumunu belirler. Arkadaki kum, duyduğunuz notaların desenlerini çizer.

Sahneler ve şarkı modu, WAV, ayrı enstrüman kanalları (stem), MIDI ve video dışa aktarımı, tablet için çok parmaklı performans modu ve makam dizileri (53 koma) vardır. Tek bir HTML dosyasıdır, internetsiz çalışır.

**Yürüyen kristaller:** Bir enstrümanın panelinde **Crystal Brush → Walk**'u açıp bir kristale tıklayın. Kristal her döngüde kendi halkasında bir nota ilerler: bir yandan yukarı çıkar, öbür yandan iner (bir daha tıklayınca ters yöne döner, bir daha tıklayınca durur). **Follow chords** açıksa yalnızca akor seslerinde durarak ilerler. **Motion → Walk** ile her 1, 2 ya da 4 döngüde bir hareket etmesini seçebilirsiniz.

Bilgisayarda en hafif ayar olan **Eco** ile açılır, böylece her makinede akıcı çalışır. Daha zengin görüntü için **File → Performance** menüsünden Light, Balanced, High ya da Ultra'yı, ekran kartına göre kendisi ayarlasın isterseniz **Auto**'yu seçin; seçiminiz hatırlanır. Telefon ve tablet hafif bir ayarla ve Auto açık olarak başlar.

Yoğun bir bilgisayarda ses cızırdar ya da kesilirse **File → Audio buffer** menüsünden **Stable**'ı seçin: ses kartına iki kat uzun bir tampon verir (yaklaşık 10 ms daha fazla gecikme). Kesilmeleri fark ederse uygulama bunu kendisi de önerir.

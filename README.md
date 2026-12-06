# CYMATICA

Make music by placing glowing crystals around instrument "hearts". Each heart sends out a ring once per loop, and whatever the ring touches plays. Distance from the heart is time, height around it is pitch, left and right is stereo. Underneath, a GPU sand plate settles into the patterns of the notes you hear.

**Open it: https://erenciracioglu-dotcom.github.io/cymatica/**

![CYMATICA](docs/screenshot.webp)

## What you can do

- **Compose by placing crystals:** a circle of crystals is a chord, a spiral is an arpeggio, a ray is a rhythm. 16 instruments and drum kits, including Turkish makam scales in exact 53-comma tuning, gamelan, tanbur and ney.
- **Shape the loops:** ring speed (½× to 2×), direction, ratchets, probability, glide, symmetry painting and pattern generators.
- **Build a song:** capture up to 8 scenes, arrange them, and play the arrangement in Song Mode.
- **Export:** WAV, stems (one WAV per instrument in a ZIP), MIDI and video. Every export contains exactly what you heard live.
- **Perform:** Perform mode gives big pads for tablets with multitouch, plus MIDI keyboard input and MIDI clock sync with a DAW.
- **Watch:** 3D cinema views (relief landscape, horizon, top-down, kaleidoscope) and four sand physics modes.

![3D relief view](docs/relief.webp)

## Notes

- It is a single HTML file with no server and no outside requests. It works offline and autosaves in your browser. To move a song to another device, use **File → Share link** or save it as a file.
- Best in Chrome or Edge, on a computer or an Android tablet. Safari and Firefox should work but have not been tested. Safari has no Web MIDI, so the MIDI features are unavailable there.
- Graphics adapt to the device. Phones and tablets start on a lighter setting, and **Auto** moves it up or down to keep the picture smooth. To choose yourself, open **File → Performance** (Eco, Light, Balanced, High, Ultra), or add `?tier=eco` to the address.
- Phones work, but a tablet or a computer is more comfortable.

## Türkçe

Parlayan "kalplerin" etrafına kristaller yerleştirerek müzik yapın. Her kalp her döngüde bir halka gönderir; halkanın değdiği her kristal çalar. Kalbe uzaklık zamanı, kalbin etrafındaki yükseklik perdeyi, sağ ve sol da stereo konumunu belirler. Arkadaki kum, duyduğunuz notaların desenlerini çizer.

Sahneler ve şarkı modu, WAV, ayrı enstrüman kanalları (stem), MIDI ve video dışa aktarımı, tablet için çok parmaklı performans modu ve makam dizileri (53 koma) vardır. Tek bir HTML dosyasıdır, internetsiz çalışır.

Görüntü ayarı cihaza uyar: telefon ve tablet daha hafif bir ayarla açılır, **Auto** görüntü akıcı kalacak şekilde ayarı yükseltir ya da düşürür. Elle seçmek için **File → Performance** menüsünü kullanın (Eco, Light, Balanced, High, Ultra) ya da adresin sonuna `?tier=eco` ekleyin.

# iymaze

[English](#english) | [Türkçe](#türkçe)

## English

A small 2D maze game written with plain JavaScript and HTML canvas. No images and no libraries.

Everything is drawn with dots. Walls are still dots, open paths are moving dots. Dots move only while you move, so when you stop (or take a screenshot) the screen looks like random noise.

### How to run
Download `index.html` and open it in a browser.

### Controls
| Key | Action |
|---|---|
| Arrow keys / WASD | Move |
| 1, 2, 3 | Choose mode in the menu |
| R | New maze |
| Esc | Menu |
| Enter | Back to menu after finishing |

### Modes
| Mode | Maze size | View |
|---|---|---|
| Easy | 21 x 15 | Wide |
| Medium | 31 x 23 | Medium |
| Hard | 45 x 33 | Narrow |

### How it works
- **Maze:** generated with depth-first search (recursive backtracker) using a stack.
- **Exit:** a random corridor cell far enough from the start. Its dots rotate.
- **Hidden walls:** every cell gets the same number of dots.
- **Collision:** circle against square.
- **Records:** completion count and best time are saved in `localStorage`.

### Known limitation
Movement is per frame, so the game runs faster on high refresh rate screens.

Variable names and code comments are in Turkish.

## Türkçe

Sade JavaScript ve HTML canvas ile yazılmış küçük bir 2D labirent oyunu. Resim ve kütüphane kullanılmadı.

Her şey noktalarla çizilir. Duvarlar sabit, yollar hareketli noktalardır. Noktalar sadece sen yürürken hareket eder. Durduğunda (veya ekran görüntüsü aldığında) ekran rastgele noktalar gibi görünür.

### Çalıştırma
`index.html` dosyasını indirip tarayıcıda aç.

### Kontroller
| Tuş | İşlev |
|---|---|
| Ok tuşları / WASD | Hareket |
| 1, 2, 3 | Menüde mod seçimi |
| R | Yeni labirent |
| Esc | Menü |
| Enter | Bitirince menüye dön |

### Modlar
| Mod | Labirent boyutu | Görüş |
|---|---|---|
| Easy (Kolay) | 21 x 15 | Geniş |
| Medium (Orta) | 31 x 23 | Orta |
| Hard (Zor) | 45 x 33 | Dar |

### Nasıl çalışır
- **Labirent:** yığın kullanan derinlik öncelikli arama ile üretilir.
- **Çıkış:** başlangıca yeterince uzak, rastgele bir koridor karesi. Noktaları döner.
- **Gizli duvarlar:** her kareye aynı sayıda nokta konur.
- **Çarpışma:** daire ve kare kontrolü.
- **Kayıtlar:** bitirme sayısı ve en iyi süre `localStorage` içinde saklanır.

### Bilinen sınır
Hareket kare başına hesaplandığı için yüksek yenileme hızlı ekranlarda oyun daha hızlı çalışır.

Değişken adları ve kod yorumları Türkçedir.

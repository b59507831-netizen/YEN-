# Multicraft Building & Mine – WorldEdit Notları

Amaç: .nbt .schem .litematic .vox .obj dosyalarını alıp 3D önizleme gösteren ve WorldEdit komutları üreten araç.

## 1. Yön Sistemi

Sağ üst köşedeki mini haritadaki ok **her zaman Z+ yönünü** gösterir.

```
        z+ (ok yönü / ileri)
x- (sol)            x+ (sağ)
        z-  (geri)
```

| Eksen | Pozitif | Negatif |
|-------|---------|---------|
| Z | ok yönünde ileri | ok yönünün tersi (geri) |
| X | sağa | sola |
| Y | yukarı | aşağı |

## 2. Referans Noktası: /1 ve /2

- `/1` ve `/2` bulunulan koordinata kilitlenir (ör. 0 100 0).
- Hareket etmek için **sadece `/shift`** kullanılır.
- Sonradan uzaklaşılsa bile tekrar `/1` `/2` yazılırsa yine **ilk kilitlenen konuma (0 100 0)** döner.
- Başlangıç: `/1` ve `/2`

## 3. Komutlar

### /shift – Seçim noktasını kaydırır
| Komut | Anlamı |
|-------|--------|
| `/shift z 5` | ok yönünde 5 blok ileri |
| `/shift z -8` | ok yönünün tersine 8 blok geri |
| `/shift x 5` | sağa 5 blok |
| `/shift x -8` | sola 8 blok |
| `/shift y 10` | 10 blok yukarı |
| `/shift y -16` | 16 blok aşağı |

### /s – Blok seçimi
`/1` `/2` konumuna konacak bloğu belirler.
```
/s stone
/s stonebrick
/s stonebrickcracked
```

### /stk – Stack (çoğalt, birbirine bitişik)
`/1 /2`, `/s stone` sonrası `/stk y 12` → stone bloğu yukarı doğru **12 tane blok** olur (sütun).
```
/stk y 12
/stk x 12
/stk z 12
/stk x -12
```

### /copy – Tek kopya
`/copy y 12` → blok sadece **12 blok ötede tek kopya** olarak konur (aradaki boşluk dolmaz).
```
/copy y 12
/copy x 12
/copy z 12
```
Kopyalanan yere gitmek için: `/shift y 12`

### /cube – Kutu / dikdörtgen prizma
```
/cube x y z (blok_adı)
```
- Eksen değerleri **toplam boyuttur**; x ve z, /1 /2 noktasının **etrafında ortalanır**.
- Yükseklik (y) yukarı doğrudur.

Örnekler:
| Komut | Sonuç |
|-------|-------|
| `/cube 5 1 1 stone` | x tarafına 2, x- tarafına 2 → toplam 5 taş, yükseklik 1, z'de ekleme yok |
| `/cube 1 2 5 stone` | x'e hiç gitmez; z'ye 2, z-'ye 2, yükseklik 2 → toplam 10 taş |

Uzun duvar için uzun /stk + /shift zinciri yerine `/cube` kullanılır.

## 4. Uzun Yol vs Kısa Yol (örnek)

Uzun:
```
/s stone
/stk y 10
/stk x 4
/shift x 1
/stk y 10
/shift x 1
...
```
Kısa: `/cube` ile tek komut.

## 5. Blok Olmayan Parçalar / Özel Bloklar (/s ile kullanılan)

(Kullanıcı bu listeyi ikinci kez de gönderdi; liste birebir aynı, tekrar eklenmedi.)

### Armor / dekor
```
armor_stand
armor_stand_pine_wood
stand
apple_0
```

### Çitler
```
fence_cherry_blossom_wood
fence_jungle_wood
fence_pine_wood
fence_birch_wood
fence_acacia_wood
fence_wood
fence_ice
```

### Cam paneller / bar
```
pane_brown_flat
pane_dark_green_flat
pane_blue_flat
pane_black_flat
pane_flat
bar_flat
bar_copper_flat
```

### Diğer
```
hopper
button_wood_off
button_stone_off
```

### Inv (envanter / eşya biçimli) bloklar
```
brick_color_inv
brick_dark_inv
basalt_brick_wall_inv
calcite_brick_wall_inv
ice_inv
obsidian_inv
brick_inv
brick_light_inv
brick_snow_inv
mossycobble_inv
sandstone_inv
redsandstone_inv
cobble_inv
```

### Pedestal / buz sarkıtı / fener
```
wood_pedestal
stone_pedestal
icicle_1
lantern_with_handle_off
```

### Merdivenler
```
ladder_copper
ladder_pine_wood
ladder_cherry_blossom_wood
ladder_birch_wood
ladder_wood
ladder_acacia_wood
ladder_steel
ladder_ice
```

### Renkli ateş
```
colored_fire:red
colored_fire:blue
colored_fire:green
colored_fire:yellow
colored_fire:orange
colored_fire:black
colored_fire:white
colored_fire:cyan
colored_fire:brown
colored_fire:dark_green
colored_fire:dark_grey
colored_fire:grey
colored_fire:violet
colored_fire:magenta
colored_fire:pink
```

### Kompost / zincir
```
composter:barrel
chains:chain_steel
chain_copper
chain_gold
```

### Tuzak kapıları
```
trapdoor_copper
trapdoor_gold
trapdoor_grill
trapdoor_steel
trapdoor_cherry_blossom_wood
trapdoor_pine_wood
trapdoor_jungle_wood
trapdoor_birch_wood
trapdoor_acacia_wood
trapdoor
```

### Kapılar (gate)
```
gate_jungle_wood
gate_cherry_blossom_wood
gate_acacia_wood
gate_pine_wood
gate_birch_wood
gate_wood
gate_ice
```

### Diğer
```
beehive_wild
barrel:barrel
apiary
campfire
```

## 6. Basamak (Stair) Blokları

Kullanım: `/s stair_default_stone`

### Amethyst geode
```
stair_amethyst_geode_amethyst
stair_amethyst_geode_amethyst_block
stair_amethyst_geode_amethyst_brick
stair_amethyst_geode_basalt
stair_amethyst_geode_basalt_block
stair_amethyst_geode_basalt_brick
stair_amethyst_geode_calcite_block
stair_amethyst_geode_calcite_brick
stair_amethyst_geode_calcite
stair_amethyst_geode_smoother_basalt
```

### Diğer materyaller
```
stair_basic_materials_brass_block
stair_charoite_block
```

### Concrete
```
stair_concrete_concrete
stair_concrete_concrete_dark_grey
stair_concrete_concrete_dark_green
stair_concrete_concrete_violet
stair_concrete_concrete_magenta
stair_concrete_concrete_pink
stair_concrete_concrete_brown
stair_concrete_concrete_grey
stair_concrete_concrete_orange
stair_concrete_concrete_green
stair_concrete_concrete_yellow
stair_concrete_concrete_red
stair_concrete_concrete_blue
stair_concrete_concrete_cyan
stair_concrete_concrete_black
stair_concrete_concrete_white
```

### Default (taş, tuğla, maden vb.)
```
stair_default_acacia_wood
stair_default_birch_wood
stair_default_pine_wood
stair_default_brick
stair_default_brick_color
stair_default_brick_dark
stair_default_brick_light
stair_default_brick_snow
stair_default_coalblock
stair_default_goldblock
stair_default_diamondblock
stair_default_cobble
stair_default_glowstone
stair_default_mossycobble
stair_default_obsidian
stair_default_packedice
stair_default_ice
stair_default_quartz_block
stair_default_quartz
stair_default_chiseled
stair_default_quartz_pillar
stair_default_redsandstone
stair_default_redsandstonesmooth
stair_default_redsandstonecarved
stair_default_extended_copperblock
stair_default_rubyblock
stair_default_stonebrickmossy
stair_default_sandstone
stair_default_sandstonecarved
stair_default_sandstonesmooth
stair_default_steelblock
stair_default_stone
stair_default_stonebrick
stair_default_stonebrickcarved
stair_default_stonebrickcracked
```

### Dragonstone / Draconis
```
stair_dragonstone_block_ice
stair_dragonstone_block_fire
stair_draconis_dragonstone_bricks_fire
stair_draconis_dragonstone_bricks_ice
stair_draconis_stone_bricks_scorched
stair_draconis_stone_bricks_frozen
```

### Hardened clay (düz)
```
stair_hardened_clay_black
stair_hardened_clay_white
stair_hardened_clay_cyan
stair_hardened_clay_blue
stair_hardened_clay_red
stair_hardened_clay_yellow
stair_hardened_clay_orange
stair_hardened_clay_brown
stair_hardened_clay_violet
stair_hardened_clay_pink
stair_hardened_clay_green
stair_hardened_clay_magenta
stair_hardened_clay_grey
stair_hardened_clay_dark_green
stair_hardened_clay_dark_grey
```

### Hardened clay (carved)
```
stair_hardened_clay_carved_green
stair_hardened_clay_carved_grey
stair_hardened_clay_carved_dark_green
stair_hardened_clay_carved_dark_grey
stair_hardened_clay_carved_pink
stair_hardened_clay_carved_magenta
stair_hardened_clay_carved_violet
stair_hardened_clay_carved_red
stair_hardened_clay_carved_blue
stair_hardened_clay_carved_cyan
stair_hardened_clay_carved_yellow
stair_hardened_clay_carved_brown
stair_hardened_clay_carved_orange
stair_hardened_clay_carved_black
stair_hardened_clay_carved_white
```

### Hardened clay (terracotta)
```
stair_hardened_clay_terracotta_cyan
stair_hardened_clay_terracotta_dark_green
stair_hardened_clay_terracotta_dark_grey
stair_hardened_clay_terracotta_grey
stair_hardened_clay_terracotta_orange
stair_hardened_clay_terracotta_green
stair_hardened_clay_terracotta_yellow
stair_hardened_clay_terracotta_blue
stair_hardened_clay_terracotta_red
stair_hardened_clay_terracotta_brown
stair_hardened_clay_terracotta_white
stair_hardened_clay_terracotta_black
stair_hardened_clay_terracotta_pink
stair_hardened_clay_terracotta_magenta
stair_hardened_clay_terracotta_violet
```

### Hardened clay (cracked)
```
stair_hardened_clay_cracked_magenta
stair_hardened_clay_cracked_violet
stair_hardened_clay_cracked_pink
stair_hardened_clay_cracked_orange
stair_hardened_clay_cracked_yellow
stair_hardened_clay_cracked_brown
stair_hardened_clay_cracked_red
stair_hardened_clay_cracked_blue
stair_hardened_clay_cracked_cyan
stair_hardened_clay_cracked_white
stair_hardened_clay_cracked_black
stair_hardened_clay_cracked_grey
stair_hardened_clay_cracked_green
stair_hardened_clay_cracked_dark_green
stair_hardened_clay_cracked_dark_grey
```

### Wool
```
stair_wool_black
stair_wool_white
stair_wool_red
stair_wool_cyan
stair_wool_blue
stair_wool_orange
stair_wool_brown
stair_wool_yellow
stair_wool_green
stair_wool_grey
stair_wool_magenta
stair_wool_violet
stair_wool_pink
stair_wool_dark_grey
stair_wool_dark_green
```

### Ahşap (bambu / soyulmuş) ve kuvars tuğla
```
stair_water_plants_bamboo_wood
stair_stripped_wood_pine
stair_stripped_wood_birch
stair_stripped_wood_acacia
stair_quartz_quartz_brick
```

## 7. /param2 – Blok Yönü (Basamaklar ve Yönlü Bloklar)

`/s` ile blok seçildikten sonra `/param2 <sayı>` yazılırsa bloğun **baktığı yön** belirlenir.

```
/s stair_concrete_concrete_red
/param2 1
```

- Sayılar, mini haritadaki oka göre (ok = Z+) ayarlanmıştır.
- Basamak Z+ yönüne bakıyorsa, Z+ yönüne karşılık gelen param2 sayısı kullanılır.
- Basamak resimleri ve yanlarındaki yön sayıları kullanıcı tarafından görsel olarak gönderilecek; gelince aşağıya yön tablosu eklenecek.

### Yön tablosu (basamak, 0–3; görsellerden çıkarıldı, doğrulanacak)
Kullanıcıya göre X+/X-/Z+/Z- etiketleri, bloğa o param2 verilince bloğun **gittiği taraf**tır. Basamakta bunu yüksek (sırt) taraf olarak okudum.

| param2 | Yön | Kaynak |
|--------|-----|--------|
| 0 | Z+ | görsel yok, 1-2-3 sırasından tahmin |
| 1 | X+ | görselde okundu |
| 2 | Z- | görselde okundu |
| 3 | X- | görselde okundu |

Sıra saat yönünde dönüyor: Z+ → X+ → Z- → X-.

## 8. Düşen Bloklar (Gravity)

Bu bloklar yerleştirildiğinde altı boşsa **aşağı düşer**. Havada duran yapılarda altına destek blok koymak gerekir; önizlemede uyarı gösterilebilir.

```
redsand
sand
gravel
cement_white
cement_balck
cement_grey
cement_dark_grey
cement_dark_green
cement_brown
cement_red
cement_magenta
cement_violet
cement_pink
cement_green
cement_orange
cement_cyan
cement_blue
cement_yellow
cement_block
```

> Not: `cement_balck` kullanıcının yazdığı gibi bırakıldı; oyundaki gerçek adı `cement_black` olabilir (doğrulanacak).

## 9. Slab (Yarım Blok) Blokları
Kullanım: `/s slab_default_stone`

### Amethyst geode
```
slab_amethyst_geode_amethyst
slab_amethyst_geode_amethyst_block
slab_amethyst_geode_amethyst_brick
slab_amethyst_geode_basalt
slab_amethyst_geode_basalt_block
slab_amethyst_geode_basalt_brick
slab_amethyst_geode_calcite_block
slab_amethyst_geode_calcite_brick
slab_amethyst_geode_calcite
slab_amethyst_geode_smoother_basalt
```

### Diğer materyaller
```
slab_basic_materials_brass_block
slab_charoite_block
```

### Concrete
```
slab_concrete_concrete
slab_concrete_concrete_dark_grey
slab_concrete_concrete_dark_green
slab_concrete_concrete_violet
slab_concrete_concrete_magenta
slab_concrete_concrete_pink
slab_concrete_concrete_brown
slab_concrete_concrete_grey
slab_concrete_concrete_orange
slab_concrete_concrete_green
slab_concrete_concrete_yellow
slab_concrete_concrete_red
slab_concrete_concrete_blue
slab_concrete_concrete_cyan
slab_concrete_concrete_black
slab_concrete_concrete_white
```

### Default (taş, tuğla, maden vb.)
```
slab_default_acacia_wood
slab_default_birch_wood
slab_default_pine_wood
slab_default_brick
slab_default_brick_color
slab_default_brick_dark
slab_default_brick_light
slab_default_brick_snow
slab_default_coalblock
slab_default_goldblock
slab_default_diamondblock
slab_default_cobble
slab_default_glowstone
slab_default_mossycobble
slab_default_obsidian
slab_default_packedice
slab_default_ice
slab_default_quartz_block
slab_default_quartz
slab_default_chiseled
slab_default_quartz_pillar
slab_default_redsandstone
slab_default_redsandstonesmooth
slab_default_redsandstonecarved
slab_default_extended_copperblock
slab_default_rubyblock
slab_default_stonebrickmossy
slab_default_sandstone
slab_default_sandstonecarved
slab_default_sandstonesmooth
slab_default_steelblock
slab_default_stone
slab_default_stonebrick
slab_default_stonebrickcarved
slab_default_stonebrickcracked
```

### Dragonstone / Draconis
```
slab_dragonstone_block_ice
slab_dragonstone_block_fire
slab_draconis_dragonstone_bricks_fire
slab_draconis_dragonstone_bricks_ice
slab_draconis_stone_bricks_scorched
slab_draconis_stone_bricks_frozen
```

### Hardened clay (düz)
```
slab_hardened_clay_black
slab_hardened_clay_white
slab_hardened_clay_cyan
slab_hardened_clay_blue
slab_hardened_clay_red
slab_hardened_clay_yellow
slab_hardened_clay_orange
slab_hardened_clay_brown
slab_hardened_clay_violet
slab_hardened_clay_pink
slab_hardened_clay_green
slab_hardened_clay_magenta
slab_hardened_clay_grey
slab_hardened_clay_dark_green
slab_hardened_clay_dark_grey
```

### Hardened clay (carved)
```
slab_hardened_clay_carved_green
slab_hardened_clay_carved_grey
slab_hardened_clay_carved_dark_green
slab_hardened_clay_carved_dark_grey
slab_hardened_clay_carved_pink
slab_hardened_clay_carved_magenta
slab_hardened_clay_carved_violet
slab_hardened_clay_carved_red
slab_hardened_clay_carved_blue
slab_hardened_clay_carved_cyan
slab_hardened_clay_carved_yellow
slab_hardened_clay_carved_brown
slab_hardened_clay_carved_orange
slab_hardened_clay_carved_black
slab_hardened_clay_carved_white
```

### Hardened clay (terracotta)
```
slab_hardened_clay_terracotta_cyan
slab_hardened_clay_terracotta_dark_green
slab_hardened_clay_terracotta_dark_grey
slab_hardened_clay_terracotta_grey
slab_hardened_clay_terracotta_orange
slab_hardened_clay_terracotta_green
slab_hardened_clay_terracotta_yellow
slab_hardened_clay_terracotta_blue
slab_hardened_clay_terracotta_red
slab_hardened_clay_terracotta_brown
slab_hardened_clay_terracotta_white
slab_hardened_clay_terracotta_black
slab_hardened_clay_terracotta_pink
slab_hardened_clay_terracotta_magenta
slab_hardened_clay_terracotta_violet
```

### Hardened clay (cracked)
```
slab_hardened_clay_cracked_magenta
slab_hardened_clay_cracked_violet
slab_hardened_clay_cracked_pink
slab_hardened_clay_cracked_orange
slab_hardened_clay_cracked_yellow
slab_hardened_clay_cracked_brown
slab_hardened_clay_cracked_red
slab_hardened_clay_cracked_blue
slab_hardened_clay_cracked_cyan
slab_hardened_clay_cracked_white
slab_hardened_clay_cracked_black
slab_hardened_clay_cracked_grey
slab_hardened_clay_cracked_green
slab_hardened_clay_cracked_dark_green
slab_hardened_clay_cracked_dark_grey
```

### Wool
```
slab_wool_black
slab_wool_white
slab_wool_red
slab_wool_cyan
slab_wool_blue
slab_wool_orange
slab_wool_brown
slab_wool_yellow
slab_wool_green
slab_wool_grey
slab_wool_magenta
slab_wool_violet
slab_wool_pink
slab_wool_dark_grey
slab_wool_dark_green
```

### Ahşap (bambu / soyulmuş) ve kuvars tuğla
```
slab_water_plants_bamboo_wood
slab_stripped_wood_pine
slab_stripped_wood_birch
slab_stripped_wood_acacia
slab_quartz_quartz_brick
```

### Slab yönü (param2)
Slab'ların `/param2` değerleri (üst/alt, yön) en sonda resim olarak gönderilecek; gelince buraya tablo eklenecek.

## 10. Görsellerden Okunan /param2 Ham Verisi (1. grup – 20 ekran görüntüsü)

Her görselde bloğun yanında bir tabela var: **tabeladaki sayı = param2**. Ekranda ortada görünen etiket (X+, X-, Z+, Z-) kullanıcının dünyaya koyduğu yön işaretidir. Bu grupta etiketin tam olarak neyi gösterdiği (bakılan yön mü, bloğun baktığı yön mü) kullanıcıyla netleştirilecek; aşağıda görselde okunan değerler **olduğu gibi** kaydedildi.

### Merdiven (ladder_pine_wood)
| param2 | Etiket |
|--------|--------|
| 2 | X+ |
| 3 | X- |
| 4 | Z+ |
| 5 | (henüz görsel yok) |

Not: Yerde yatık duran merdiven görselinde (tabela 1, etiket X+) sayı 1 okundu; bu, zemine yerleştirme olabilir.

### Çit kapısı (gate_wood) ve çelik çubuk (bar_flat)
| Blok | param2 | Etiket |
|------|--------|--------|
| gate_wood | 1 | X+ |
| gate_wood | 2 | Z- |
| bar_flat | 1 | X+ |
| bar_flat | 2 | Z- |

### Tuzak kapısı (trapdoor, dikey)
| param2 | Etiket |
|--------|--------|
| 4 | Z- |
| 8 | Z+ |
| 12 | X- |
| 16 | X+ |

### Duvar düğmesi (button_stone_off)
| param2 | Etiket |
|--------|--------|
| 1 | X+ |
| 2 | Z- |
| 3 | X- |
| 20 | Z+ |

### Slab (slab_amethyst_geode_calcite)
| param2 | Etiket | Görünüm |
|--------|--------|---------|
| 1 | Z- (ortada), X+ (solda) | net okunamadı |
| 16 | X+ (ortada) | dik duran slab gibi görünüyor |
| 20 | Z- (ortada), X- (sağda) | yukarı (ters) konumlu slab gibi görünüyor |

> Bu grupta stair görseli yoktu; stair ve diğer slab yönleri sonraki görsellerden eklenecek.

## 11. Görsellerden Okunan /param2 Ham Verisi (2. grup – 17 ekran görüntüsü)

Test düzeni: /1 /2 aynı noktada (-987, 10001, -9880); her denemede /s ile blok, /param2 ile yön verilip yanına bir tabela konuyor. Görünen blok, en son konan tabelanın sayısına aittir (ekran görüntüsü saatlerinden sıralandı). WorldEdit mesajları: `position 1 set to (x,y,z)`, `1 nodes set`, `1 nodes altered`.

### Basamak (mavi stair)
| param2 | Okunan | Güven |
|--------|--------|-------|
| 1 | yüksek taraf X+ | orta |
| 2 | yüksek taraf Z- | orta |
| 3 | yüksek taraf X- | orta |
| 10 | yan yatmış basamak gibi | düşük, yön okunamadı |
| 20 | ters (tavan) basamak | düşük, yön okunamadı |
| 22 | ters (tavan) basamak | düşük, yön okunamadı |

### Slab / mikro slab
| Blok | param2 | Etiket | Not |
|------|--------|--------|-----|
| slab_amethyst_geode_calcite | 1 | Z- (ortada) | alçak slab gibi, net değil |
| slab_amethyst_geode_calcite | 4 | Z- | dik duran slab gibi |
| slab_amethyst_geode_calcite | 12 | X- | dik duran slab gibi |
| slab_amethyst_geode_calcite | 16 | X+ | dik duran slab gibi |
| microslab_default_glass_y… (Sarı Cam Mikro Döşeme, adı kesik görünüyor) | 4 | Z- | |
| microslab_default_glass_y… | 8 | Z+ | |
| microslab_default_glass_y… | 12 | X- | |

### Duvar düğmesi (button_stone_off) – önceki grubu doğruluyor
| param2 | Etiket |
|--------|--------|
| 1 | X+ |
| 2 | Z- |
| 3 | X- |

## 12. Zemin ve Şekil Komutları

### /outset h – Seçimi yatay genişletir
Tek blok seçiliyken (/1 /2 aynı nokta):
| Komut | Sonuç |
|-------|-------|
| `/outset h 1` | tek blok |
| `/outset h 2` | 9 blok (3x3) |

- Genişletme sonrası `/s stone` yazılırsa karenin tamamı stone olur.
- Genişletilen miktar **aynı sayıda geri alınmalı** (`/outset h 10` → iş bitince `/outset h -10`), yoksa /1 ve /2 ayrı kalır.
- Doğrulanacak: kenar uzunluğu formülü (N=1 → 1, N=2 → 3x3 görünüyor; 2N-1 olabilir).

### /mix – Karışık blok
```
/mix stone glowstone
/mix stone 10 glowstone 2
```
Sayılar oran belirler: ikinci örnekte glowstone çok az olur.

Tipik akış:
```
/outset h 10
/mix stone 2 glowstone 5
/outset h -10
```

### Silindir
| Komut | Sonuç |
|-------|-------|
| `/cyl y 1 10 stone` | düz, içi dolu yuvarlak (yükseklik 1, 10 ölçülü) |
| `/hcyl y 1 10 stone` | içi boş, sadece dış halka |
| `/cyl x 1 10 stone` | X ekseninde |
| `/cyl z 1 10 stone` | Z ekseninde |

- `cyl` en fazla **70**.
- Doğrulanacak: 10 değeri yarıçap mı çap mı (kullanıcı "10 çaplık" dedi).

### Küre ve yarım küre
| Komut | Sonuç | Üst sınır |
|-------|-------|-----------|
| `/hspr 10 stone` | küre (düz değil, 3D) | 10 |
| `/hdo 20 stone` | içi boş yarım küre | 20 |
| `/do 20 stone` | içi dolu yarım küre | 20 (varsayım) |

## 13. Uygulama Gereksinimleri

### Genel
- Girdi: .nbt .schem .litematic .vox .obj
- Önce Claude içinde önizleme testi, sonra GitHub'da APK.
- Büyük yapılarda önizleme çalışmalı (örnek: 124x127x111, 148.487 blok). Şu an göstermiyor; düzeltilecek.
- Önizlemede yakınlaşma/uzaklaşma, sağa-sola gitme ve dikkatli bakma kontrolleri düzgün olacak.

### Komut çıktısı
- Yapı 60.000 karakter ise **10.000 karakterlik 6 parça** olarak verilecek.
- Her parçaya ayrı **Kopyala** butonu.
- Toplu indirme için **PDF** seçeneği, ayrıca **TXT** indirme.
- TXT ve PDF butonları tıklanınca **doğrudan indirilenlere** insin.
- İndirilen TXT ve PDF dosyaları cihazın **İndirilenler (Downloads) klasörüne** kaydedilecek.
- TXT ve PDF içinde **başlık veya açıklama metni olmayacak** ("Parça1" gibi etiketler yazılmayacak). Dosyada **sadece komut satırları** bulunacak.
- Varsayım: /1 ve /2 yalnızca yapının mantığı gerektirdiği yerde (ilk parçanın başında) komut olarak yer alır; her parçaya fazladan eklenmez.

### Blok kaydı
- Daha önce yazılan tüm bloklar uygulamada kayıtlı kalacak, **silinmeyecek**.
- Yeni blok eklenince eskilerin üstüne eklenecek (kayıt korunacak).
- Her blok adının bir rengi olacak. Yeni eklenen bloğun rengini uygulama kendisi tahmin edecek, kullanıcı değiştirebilecek.

### 2D piksel modu
- 3D'nin dışında 2D piksel sanatı modu.
- Yüklenen resim 16x, 32x, 64x, 128x, 256x seçenekleriyle işlenecek.
- Aynı şekilde 10.000 karakterlik parçalara bölünecek ve önizleme alanı olacak.

### Kullanıcının vereceği ek bilgiler
- Uygulamada kullanılacak blok adları (renkleriyle uyumlu).
- Örnek komut kodları.

---
*(Devamı gelecek – kullanıcı "bitti" diyene kadar yeni metinler bu dosyaya eklenecek.)*

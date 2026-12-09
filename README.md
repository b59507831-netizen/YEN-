# Multicraft WE

Yapı dosyalarını (.nbt .schem .litematic .vox .obj) 3D önizleyen ve WorldEdit komutu üreten uygulama. Resimden 2D piksel sanatı da yapar.

## Dosyalar ve GitHub'daki yerleri

| İndirdiğin dosya | GitHub'da yazacağın yol |
|------------------|-------------------------|
| index.html | www/index.html |
| package.json | package.json |
| capacitor.config.json | capacitor.config.json |
| android.yml | .github/workflows/android.yml |
| README.md | README.md |
| NOTLAR.md | NOTLAR.md |

## APK yapma adımları

1. github.com'da **New repository** → ad: `multicraft-we` → **Create repository**.
2. Depoda **Add file → Create new file**. Ad kutusuna yolu yaz (ör. `www/index.html`; `/` yazınca klasör oluşur), dosyanın içeriğini yapıştır, **Commit changes**. Bunu tablodaki 6 dosya için tekrarla.
3. **Actions** sekmesi → **Build APK** → **Run workflow**.
4. 5-10 dakika sonra bitince çalışmaya tıkla → en alttaki **Artifacts** → `multicraft-we-apk` indir → zip içindeki `app-debug.apk` dosyasını telefona kur.

## Bilinen sınırlar

- Komutlar `/1 /2`, `/shift`, `/s`, `/stk x` ile üretilir. `/cube`, `/mix`, `/cyl` henüz kullanılmıyor.
- `/stk N` toplam blok sayısı varsayıldı (üstteki kutudan değiştirilir).
- Yönlü bloklar (basamak, slab) için param2 henüz üretilmiyor.
- Blok adları sadece yazıldığı gibi aktarılır; Minecraft adı → Multicraft adı eşlemesi yok.
- Three.js ve jsPDF internetten yüklenir; APK internetsiz çalışmaz.
- Android 11+ cihazlarda İndirilenler'e doğrudan yazma garanti değil.

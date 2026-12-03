# ScaleX

**Sarix Studio** · Müzik teorisi bilmeden çal: anahtarı seç, yanlış nota çalmasın. (Eski adı ScaleLock.)

## Ne yapar?

MIDI klavyenle çaldığın notaları seçtiğin diziye (Do majör, La minör, Hicaz…) oturtur: hangi tuşa basarsan bas, kulağa doğru gelir.

- **Akor modu:** tek tuşa bas, dizinin akoru çalsın. Birlikte, strum ya da tempoya uyan arpej olarak çalabilir.
- **Akor tuşları:** alttaki beyaz tuşlar (bilgisayar klavyesinde 1–7) dizinin akorlarını çalar, üstte melodi çalmaya devam edersin.
- **Akor yürüyüşü önerisi:** ruh hâli seç (Mutlu, Hüzünlü, Epik, Romantik, Karanlık, Doğu), 4 ya da 8 akorluk yürüyüş öner; beğenmediğin akoru değiştir, MIDI'yi DAW'ına sürükle.
- **Anahtar bulucu:** şarkının tonunu bilmiyorsan çal, ScaleX tahmin etsin; tek tıkla ayarla.
- **Akıllı akor geçişi ve ritim:** akorlar en yakın yere geçer; Pop, Reggaeton, Balad ya da Arabesk ritmiyle çalabilir.

## İndir

En son sürüm: **[Releases](../../releases/latest)** sayfası.

| Sistem | Dosya |
|---|---|
| macOS (Apple Silicon + Intel) | `ScaleX-macos.pkg`: çift tıkla, kur |
| Windows 10/11 (64-bit) | `ScaleX-windows.exe`: çift tıkla, kur |
| Linux | `ScaleX-linux.zip`: aç, `install.sh` çalıştır |

Kurulumla iki şey gelir: DAW'da kullanılan **plugin** ve DAW'sız açılan **ScaleX uygulaması**.

**Bir kez kurman yeter.** Yeni sürüm çıkınca ScaleX'in üstünde **Güncelle** düğmesi görünür; basınca yeni sürüm iner ve kurulur.

## macOS

1. `ScaleX-macos.pkg` dosyasına çift tıkla.
2. "Doğrulanamayan geliştirici" uyarısı çıkarsa: **Sistem Ayarları → Gizlilik ve Güvenlik → Yine de Aç**, sonra dosyayı tekrar aç.
3. Devam → Yükle (Mac şifren istenir).
4. Plugin AU ve VST3 olarak kurulur (VST3: `/Library/Audio/Plug-Ins/VST3/Sarix Studio`). Uygulama: **Uygulamalar → Sarix Studio → ScaleX**.

## Windows

1. `ScaleX-windows.exe` dosyasına çift tıkla.
2. "Windows bilgisayarınızı korudu" uyarısı çıkarsa: **Ek bilgi → Yine de çalıştır**.
3. Kur. Plugin `C:\Program Files\Common Files\VST3\Sarix Studio` klasörüne gider. Uygulama: **Başlat menüsü → Sarix Studio → ScaleX**.

## Linux

Zip'i aç, klasörde `./install.sh` çalıştır. VST3 `~/.vst3/Sarix Studio`, LV2 `~/.lv2` içine kurulur (sudo gerekmez).

## DAW'da açma

Bütün Sarix uygulamaları bilgisayarında ve DAW'ın plugin listesinde **Sarix Studio** adı altında toplanır.


Plugin listesini yeniden tara. FL Studio: **Options → Manage plugins → Find plugins**. Logic: açılışta kendisi tarar. Reaper: **Preferences → Plug-ins → VST → Re-scan**. ScaleX, *Sarix Studio* altında **enstrüman** olarak görünür. Yeni bir enstrüman kanalına ekle, MIDI klavyenle çal. ScaleX'in MIDI çıkışını başka bir enstrümana da gönderebilirsin.

Eski **ScaleLock** kurulumu güncellemede kendiliğinden kaldırılır. ScaleLock kullanan eski projelerde ScaleX'i yeniden eklemen gerekir.

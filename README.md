# ScaleLock

Müzik teorisi bilmeden çal: anahtarı seç, yanlış nota çalmasın.

## İndir

En son sürüm: **[Releases](../../releases/latest)** sayfası.

| Sistem | Dosya |
|---|---|
| macOS (Apple Silicon + Intel) | `ScaleLock-macos.pkg`: çift tıkla, kur |
| Windows 10/11 (64-bit) | `ScaleLock-windows.exe`: çift tıkla, kur |
| Linux | `ScaleLock-linux.zip`: aç, `install.sh` çalıştır |

Kurduktan sonra plugin kendini günceller: yeni sürüm çıkınca plugin'in üstünde **Güncelle** düğmesi görünür.

## macOS

1. `ScaleLock-macos.pkg` dosyasına çift tıkla.
2. "Doğrulanamayan geliştirici" uyarısı çıkarsa: **Sistem Ayarları → Gizlilik ve Güvenlik → Yine de Aç**, sonra dosyayı tekrar aç.
3. Devam → Yükle (Mac şifren istenir).

## Windows

1. `ScaleLock-windows.exe` dosyasına çift tıkla.
2. "Windows bilgisayarınızı korudu" uyarısı çıkarsa: **Ek bilgi → Yine de çalıştır**.
3. Kur. Plugin `C:\Program Files\Common Files\VST3` klasörüne gider. DAW açıksa yükleyici kapatmayı teklif eder.

## Linux

Zip'i aç, klasörde `./install.sh` çalıştır. VST3 `~/.vst3`, LV2 `~/.lv2` içine kurulur (sudo gerekmez).

## DAW'da açma

Plugin listesini yeniden tara. FL Studio: **Options → Manage plugins → Find plugins**. Reaper: **Preferences → Plug-ins → VST → Re-scan**. ScaleLock, *CanBmaj7* altında enstrüman olarak görünür.

# Luma

PC ekranındaki görüntüyü aynı Wi-Fi ağındaki telefona aktaran Windows uygulaması. **Ses aktarılmaz, bilgisayarda çalmaya devam eder.** Kulaklığın PC'ye bağlıyken videoyu telefondan izlemek için tasarlandı.

Telefona uygulama kurmak gerekmez: QR kodunu okut, tarayıcıda izle.

## Özellikler

- Tüm ekranı veya tek bir pencereyi yayınlama
- NVIDIA NVENC ile kodlama, yoksa işlemci (x264) ile yedek yol
- Hazır profiller: Akıcı, Dengeli, Kalite, Film
- Otomatik kalite (gerektiğinde bit hızını düşürür)
- QR kod ile bağlanma, her yayında değişen gizli bağlantı
- HTTPS ve tek izleyici seçenekleri
- Yayın istatistikleri, ayarları hatırlama, sistem tepsisi

## Gereksinimler

- Windows 11
- [Python](https://www.python.org/downloads/) (kurulumda "Add to PATH" işaretli olmalı)
- PC ile aynı ağda, güncel tarayıcılı bir telefon

## Kurulum

1. Depoyu indir (**Code → Download ZIP**) ve bir klasöre çıkar.
2. `kur.bat` dosyasını çalıştır. Python paketlerini, FFmpeg'i ve MediaMTX'i indirir.
3. `baslat.bat` ile uygulamayı aç.

İsteğe bağlı: `exe_yap.bat`, `dist\Luma` klasöründe `Luma.exe` oluşturur. Uygulama bu klasörün tamamıyla birlikte çalışır.

## Kullanım

1. Kaynak olarak bir ekran veya pencere seç.
2. Bir profil seç ve **Yayını başlat** düğmesine bas.
3. Windows güvenlik duvarı sorarsa yalnızca **özel ağlara** izin ver.
4. Telefonla QR kodunu okut.

HTTPS açıkken telefon "bağlantı güvenli değil" uyarısı verebilir. Sertifikayı kendi bilgisayarın ürettiği için bu beklenen bir durumdur. Yalnızca adres kendi bilgisayarının adresiyse devam et.

## Güvenlik

- Yalnızca yerel ağda kullanılmak üzere tasarlandı. Modemden port yönlendirme yapma.
- Bağlantı adresi şifre yerine geçer. QR kodunu ve adresi paylaşma.
- HTTPS kapatılırsa bağlantı adresi ağda şifresiz gider.

## Sorun giderme

| Sorun | Deneyebileceklerin |
|---|---|
| Takılma | "Akıcı" veya "Film" profili, 5 GHz Wi-Fi, PC'yi kabloyla bağlama |
| Telefon bağlanamıyor | Aynı ağda olduklarını, güvenlik duvarını ve modemdeki "AP isolation" ayarını kontrol et |
| Siyah ekran | DRM korumalı içerikler yakalanamayabilir |
| Yayın kesiliyor | `luma.log` dosyasına bak, seçili pencereyi küçültme veya kapatma |

## Bilinen sınırlamalar

- Proje erken aşamada ve her donanımda test edilmedi.
- Görüntü sese göre biraz gecikebilir.
- Android uygulaması ve otomatik cihaz keşfi yoktur.
- Otomatik kalite, düşürdüğü bit hızını kendiliğinden geri yükseltmez.

## Kullanılan projeler

[FFmpeg](https://ffmpeg.org/) · [MediaMTX](https://github.com/bluenviron/mediamtx) · [PySide6](https://doc.qt.io/qtforpython/) · [qrcode](https://pypi.org/project/qrcode/) · [cryptography](https://pypi.org/project/cryptography/)

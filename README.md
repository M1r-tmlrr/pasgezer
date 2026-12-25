<p align="center">
  <img src="docs/pasgezer.png" width="96" alt="Pasgezer">
</p>

<h1 align="center">Pasgezer</h1>

<p align="center">
  Windows'un masaüstünü ve günlük programlarını değiştiren, Rust ile yazılmış altı program. Tek kurulum dosyası.<br>
  <i>Pas (Rust) + gezer (Gezgin)</i>
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Son sürümü indir</b></a>
</p>

<p align="center">
  <img src="docs/kurulum.png" width="760" alt="Kurulum ekranı">
</p>

## İçindekiler

| Program | Ne işe yarar |
|---|---|
| **Selenia** | Ada, dock, arama ve bildirimler |
| **Raf** | Dosya yöneticisi |
| **Perde** | Video ve müzik oynatıcı |
| **Kare** | Resim gösterici |
| **Satır** | Metin düzenleyici |
| **Kadran** | Bilgisayar ayarları |

## Kurulum

1. [Releases](../../releases/latest) sayfasından `Pasgezer-Kurulum.exe` dosyasını indir ve aç.
2. İstemediğin programların işaretini kaldır, **Kur**'a bas. Yönetici izni gerekmez.

Dosya imzalı olmadığı için Windows uyarı gösterebilir. Güncellemek için yeni sürümün kurulum dosyasını açman yeterli. Kaldırmak için: Windows Ayarlar > Uygulamalar > Pasgezer.

Windows 11 (64 bit) üzerinde geliştirildi, Windows 10'da denenmedi.

## Telefon uygulaması

[Releases](../../releases/latest) sayfasındaki `Selenia.apk`, telefonunu bilgisayara bağlar: fare, klavye, medya ve bildirimler. Android 8 ve üzeri.

Telefon ve bilgisayar aynı Wi-Fi'de olmalı. Uygulamada **Eşleme kodu iste**'ye bas, bilgisayarda çıkan kodu gir. Eski bir Selenia uygulaması kuruluysa önce onu kaldır, imzası farklı olduğu için üstüne kurulmaz.

## Gezgin'siz mod

İstersen Windows, Dosya Gezgini (`explorer.exe`) yerine Selenia ile açılır; masaüstünü, duvar kâğıdını ve simgeleri Raf gösterir.

- Bu mod için **altı programın hepsi gereklidir**. Varsayılan olarak kapalıdır.
- Gezgin'i geri getirmek için: **Ctrl + Alt + Shift + E**, kalıcı olarak kapatmak için: Selenia Ayarlar > Genel.
- **Alt + Tab** son kullandığın pencereden başlar. Bir pencereyi oradan kapatmak için karttaki **x**'e bas, orta tuşla tıkla ya da **Delete**'e bas.
- Bu modda **Ctrl + Esc**, **Win + .** (emoji paneli) ve **Win + PrtSc** çalışmaz.
- Bu modda Windows, internetten inen imzasız programlar için uyarısını gösteremez. Raf ile açarsan Raf sorar. Tarayıcıdan açılmıyorsa dosyayı Raf'ta aç.
- Yeni ve deneyseldir, az sayıda bilgisayarda denendi.

## Lisans

Kişisel ve ticari olmayan kullanım için ücretsizdir, kaynak kodu açık değildir. Ayrıntılar [LICENSE](LICENSE) dosyasında. Yazı tipleri SIL Open Font License, simgelerin bir kısmı [Lucide](https://lucide.dev) (ISC) lisanslıdır.

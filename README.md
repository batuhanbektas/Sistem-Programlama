# tarsau - Arşivleme Aracı 

## Proje Hakkında
Bu proje, Sakarya Üniversitesi Bilgisayar Mühendisliği Sistem Programlama dersi kapsamında geliştirilmiş bir komut satırı arşivleme aracıdır. `tar`, `rar` veya `zip` gibi çalışır ancak **sıkıştırma (compression) yapmaz**. Birden fazla metin (ASCII) dosyasını tek bir `.sau` uzantılı arşiv dosyasında birleştirir ve istendiğinde orijinal dosya izinlerini (okuma, yazma, çalıştırma) koruyarak geri çıkarır.

## Özellikler ve Sınırlar
* **Sadece Metin Dosyaları:** Program yalnızca ASCII formatındaki metin dosyalarını kabul eder (Karakter başına 1 bayt). Uyumsuz dosyalarda işlem durdurulur.
* **Kapasite:** En fazla 32 adet dosya arşivlenebilir.
* **Boyut Sınırı:** Giriş dosyalarının toplam boyutu 200 MB'ı geçemez.
* **POSIX Standartları:** Geliştirme sürecinde alt seviye POSIX dosya sistemi çağrıları (`open`, `read`, `write`, `chmod`, `mkdir` vb.) kullanılmıştır.

## Kurulum ve Derleme
Proje `make` aracı ile Linux/Unix ortamlarında kolayca derlenebilir. Terminalde proje dizinine giderek şu komutları çalıştırabilirsiniz:

```bash
# Projeyi derlemek için:
make

# Üretilen derlenmiş dosyaları (.o ve çalıştırılabilir dosya) temizlemek için:
make clean

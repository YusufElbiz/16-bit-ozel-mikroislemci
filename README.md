# 16-Bit Özel Mikroişlemci Tasarımı ve Uygulaması

Logisim üzerinde tasarlanmış 16-bit özel mikroişlemci projesi.

## Proje İçeriği

| Dosya | Açıklama |
|-------|----------|
| `yusufelbiz.circ` | Logisim devre dosyası (ana mikroişlemci tasarımı) |
| `kodlar.txt` | ROM bellek içeriği (program kodları) |
| `ram_verileri.txt` | RAM başlangıç verileri |
| `rapor_organizasyon_mimari.docx` | Organizasyon ve mimari raporu |
| `Ekran görüntüsü 2026-06-27 152011.png` | Devre ekran görüntüsü |

## Mimari Özellikler

- **Veri yolu genişliği:** 16 bit
- **Adres yolu genişliği:** 16 bit
- **Genel amaçlı kayıtlar:** R0 – R7
- **ALU işlemleri:** Toplama, çıkarma, karşılaştırma, AND, OR
- **Bellek:** ROM (program) ve RAM (veri)

## Kurulum ve Çalıştırma

1. [Logisim](http://www.cburch.com/logisim/) veya [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution) uygulamasını indirin.
2. `yusufelbiz.circ` dosyasını Logisim ile açın.
3. Simülasyonu başlatmak için **Simulate → Ticks Enabled** seçeneğini etkinleştirin veya saat (Clock) bileşenini kullanın.

## Program Belleği

ROM içeriği `kodlar.txt` dosyasında Logisim ham formatında (`v2.0 raw`) saklanmaktadır. Gerekirse bu veriler devre içindeki ROM bileşenine yüklenebilir.

## RAM Verileri

`ram_verileri.txt` dosyası RAM'in başlangıç durumunu içerir.

## Lisans

Bu proje eğitim amaçlıdır.

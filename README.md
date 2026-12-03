# STM32 LED Kontrolü ve Flash Bellek

STM32 Blue Pill kartında HAL ile yazılmış LED kontrol uygulaması.
LED seçilen sayıda (4-7) yanıp söner, 5 saniye bekler ve döngü tekrarlanır.

## Özellikler
- TIM2 kesmesiyle çalışan durum makinesi
- Butona kısa basınca yanıp sönme sayısı artar (4'ten 7'ye, sonra tekrar 4)
- Ayar Flash bellekte saklanır, güç kesilse de korunur
- Açılışta buton 3 saniye basılı tutulursa varsayılana (4) döner

## Bağlantılar
- LED: PC13 (kart üzerindeki)
- Buton: PA0 (basılınca LOW)

## Not
Depoda yalnızca main.c bulunur; proje dosyaları STM32CubeIDE ile oluşturulmalıdır.

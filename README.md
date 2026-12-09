# Python alıştırmaları · RPG karakteri oluşturma

Bir karaktere yedi puan dağıtıp sonucunu metin tabanlı bir karakter kartı olarak gösteren Python alıştırması. `create_character` fonksiyonu isim, güç, zekâ ve karizma değerlerini alır. Girdiler kurallara uymadığında hangi değeri düzeltmen gerektiğini belirten bir mesaj döndürür.

[Defteri incele](rpg_character_making.ipynb) · [Google Colab’da çalıştır](https://colab.research.google.com/github/mangaltepe/PyhtonTrainings/blob/main/rpg_character_making.ipynb)

## Örnek

Defterde fonksiyonun tanımlandığı hücreyi çalıştırdıktan sonra şu çağrıyı deneyebilirsin.

```python
print(create_character("ren", 4, 2, 1))
```

```text
ren
STR ●●●●○○○○○○
INT ●●○○○○○○○○
CHA ●○○○○○○○○○
```

Her özellik 1 ile 4 arasında bir tam sayı olmalı ve üç değerin toplamı 7 etmeli. Karakter adı 1–10 karakter uzunluğunda olmalı ve boşluk içermemeli. Örnekte gücü 4’ten 3’e indirerek toplam puan kontrolünün döndürdüğü mesajı görebilirsin.

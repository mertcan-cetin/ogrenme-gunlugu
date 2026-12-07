# C++ Tek Boyutlu Diziler

## Nerede karşılaştım?
Bilgisayar mühendisliği 1. sınıf programlama dersinde birden fazla benzer veriyi tek bir değişken adı altında tutma ve döngülerle işleme konusunu çalışırken karşılaştım.

## Ne öğrendim?
C++ dilinde diziler, aynı veri tipine sahip sabit sayıdaki elemanı bellekte ardışık olarak saklayan veri yapılarıdır. Dizi indeksleri sıfırdan başlar ve `for` döngüleri ile tüm elemanlara hızlıca erişilip toplama veya arama gibi işlemler yapılabilir.

## Örnek
```cpp
#include <iostream>
using namespace std;

int main() {
    int notlar[5] = {85, 90, 78, 92, 88};
    int toplam = 0;

    for (int i = 0; i < 5; i++) {
        toplam += notlar[i];
    }

    cout << "Ortalama: " << toplam / 5.0 << endl;
    return 0;
}
```

## Kaynak
[GitHub - C++ Diziler Ders Notu](https://github.com/sinanilyas/cpp/tree/master/Windows/22%20diziler)

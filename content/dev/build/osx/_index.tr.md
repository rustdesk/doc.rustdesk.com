---
title: "macOS"
weight: 21
description: "RustDesk'i macOS'ta Homebrew, vcpkg, Rust ve Sciter veya Flutter ile derleyin. Bu kılavuz, masaüstü derlemeleri için araç zinciri kurulumunu, bağımlılıkları ve paketleme akışını ele alır."
keywords: ["RustDesk", "macOS", "derleme", "Xcode"]
---

Bu kılavuzu, RustDesk'i macOS'ta `Xcode`, `Homebrew`, `vcpkg`, Rust ve Sciter veya Flutter masaüstü yığını ile derlemek için kullanın.

Bunu yapmanın birden fazla yolu vardır; bu kılavuz `Xcode`, `Git` ve `Homebrew` kurulu olduğunu varsayar.

## Hangi macOS derleme yolunu kullanmalısınız?

| İhtiyaç | En uygun yol |
| --- | --- |
| Geleneksel masaüstü arayüzünü derleme | Sciter |
| Daha yeni masaüstü yığınını derleme | Flutter |
| Paylaşılan yerel bağımlılıkları hazırlama | Homebrew + `vcpkg` + Rust |

## macOS derleme kontrol listesi

- `Xcode`, `Git` ve `Homebrew` kurulu olduğunu doğrulayın.
- Homebrew üzerinden gerekli paketleri kurun.
- `vcpkg` deposunu klonlayıp başlatın, ardından `VCPKG_ROOT` değişkenini dışa aktarın.
- Rust'ı `rustup` ile kurun ve yapılandırın.
- RustDesk kaynak deposunu ve alt modüllerini klonlayın.
- Derlemeden önce Sciter çalışma zamanını veya Flutter araç zincirini ekleyin.

En büyük zorluk, muhtemelen birbiriyle uyumlu çalışan tüm araçların sürümlerini bulmak olacaktır; özellikle de Xcode ve LLVM gibi araç zincirinin bazı bölümleri macOS sürümünüz tarafından belirlenir. Bu kılavuzda kullanılan sürümler muhtemelen sizin kullanmanız gereken sürümler değildir. Hangi sürümleri kullanacağınıza karar vermek için ilk adım, derlemek istediğiniz RustDesk sürümüne ait [GitHub derleme iş akışına](https://github.com/rustdesk/rustdesk/blob/master/.github/workflows/flutter-build.yml) göz ataktır. Sayfanın sol üst kısmından görmek istediğiniz dosya için etiketi seçin. Ancak bu her zaman çalışmayabilir, çünkü GitHub runner ile birlikte gelen macOS araçları yerel sisteminizdeki sürümlerle aynı olmayabilir.

### Dışa aktarma
`export`, çeşitli ortam değişkenlerini ayarlamak için kullanılır. `export` komutunu çalıştırdığınızda, bu değişken yalnızca geçerli terminal oturumu için ayarlanır; bu nedenle RustDesk'i derlemek için şimdi veya ileride kullanmak istediğiniz her yeni terminal penceresi için bu işlemleri tekrarlamanız gerekir. Genel olarak, tüm `export` değerlerini her açılan terminalde otomatik olarak çalıştırılan bir betiğe eklemek daha uygundur; örneğin `~/.bash_profile`. Burada listelenen `export` komutlarının tamamı dosyaya doğrudan eklenebilir, ancak dosya *yeni* bir terminal açılana kadar okunmadığından komutların geçerli terminalde de çalıştırılması gerekir.

## Homebrew ile kullanacağımız araçları yükleyin

```sh
brew install python3 create-dmg nasm cmake gcc wget ninja pkg-config wget rustup
```

Hedef klasörlerin bir kısmı sistemimizde bulunmadığından bazı kurulumlar başarısız olabilir. Bu durumda klasörü oluşturun, sahibi ve izinlerini ayarlayın ve `brew` komutunu tekrar çalıştırın. `/usr/local/include` yoksa örnek:
```sh
sudo mkdir /usr/local/include
sudo chown <username>:admin /usr/local/include
sudo chmod 775 /usr/local/include
```

## vcpkg yükleyin
Vcpkg, RustDesk'in kullandığı C/C++ bağımlılıklarını yönetmek için kullanılır. Kurulum yerini belirleyin ve `vcpkg` klasörünün bulunmasını istediğiniz klasörden aşağıdaki komutu çalıştırın. Bu örnekte konum olarak `/Users/<username>/repos/` kullanılmış ve sürüm olarak `2023.04.15` etiketi kullanılmıştır.

```sh
git clone https://github.com/microsoft/vcpkg
cd vcpkg
git checkout 2023.04.15
./bootstrap-vcpkg.sh -disableMetrics
./vcpkg install libvpx libyuv opus aom
export VCPKG_ROOT=~/repos/vcpkg
```

## Rust'ı yükleyin ve yapılandırın
Rust'ı yönetmek için yukarıda Homebrew ile zaten kurulan `rustup` kullanıyoruz. Ancak yine de yapılandırılması gerekiyor. Talimatları izleyin ve hem `rustup` hem de `rustc` değerlerinin `PATH` içinde olduğundan emin olun. Bu örnekte Rust sürümü `1.75.0` kullanıyoruz, ancak farklı bir sürüm kullanmanız gerekebilir. `rustup` ile Rust'ın birden fazla sürümünü kurabilir ve yönetebilirsiniz.

```sh
rustup-init
rustup default 1.75.0
rustup component add rustfmt
```
Kurulu Rust araç zincirlerine ve varsayılan araç zincirine genel bir bakış için `rustup show` komutunu çalıştırın.

## RustDesk kaynak dosyalarını indirin

RustDesk kaynak dosyalarının konumunu belirleyin ve `rustdesk` klasörünün bulunmasını istediğiniz klasörden aşağıdaki komutu çalıştırın. Bu örnekte konum olarak `/Users/<username>/repos/` kullanılmıştır.

```sh
git clone --recurse-submodules https://github.com/rustdesk/rustdesk
cd rustdesk/libs/portable/
python3 -m pip install --upgrade pip
pip3 install -r requirements.txt
```

`python3` veya `pip` bilinmiyorsa, bunları `PATH` şu şekilde ekleyin (kendi gerçek klasör adlarınızı kullanın):
```sh
export PATH=~/Library/Python/3.9/bin:$PATH
```
Bu tamamlandığında, başarısız olan komut(lar)ı tekrar çalıştırın. `~/.bash_profile` dosyasını da düzenlemeyi unutmayın.

## Kullanıcı arayüzü bileşenlerini yükleyin
RustDesk hem [Sciter](https://sciter.com/) hem de [Flutter](https://flutter.dev/) kullanılarak derlenebilir. Her ikisi de ek bileşenler gerektirir, bu nedenle ilgili sürüm için adımları izleyin veya her ikisini de izleyin.

### Sciter

`rustdesk` klasöründen şu komutu çalıştırın:
```sh
wget https://github.com/c-smile/sciter-sdk/raw/master/bin.osx/libsciter.dylib
```

### Flutter

[FVM](https://fvm.app/), hangi Flutter sürümünün kullanılacağını yönetmenizi sağlar ve farklı Flutter sürümlerini kolayca denemek için en kolay yöntem olabilir.

```sh
brew tap leoafarias/fvm
brew install fvm cocoapods
```
Örneğin Flutter `3.16.9` sürümünü şu şekilde yükleyip kullanın:

```sh
fvm global 3.16.9
```
FVM, farklı projeler için farklı Flutter sürümleri sunabilen daha karmaşık bir kurulumu kullanmak üzere tasarlanmıştır, ancak bu bu kılavuzun kapsamı dışındadır. Bunun yerine, FVM'in sağladığı varsayılan Flutter'ın konumunu `PATH` dosyanıza manuel olarak ekleyin; bu da Flutter sürümünü değiştirmek için `fvm global` kullanmanız gerektiği anlamına gelir:

```sh
export PATH=$HOME/fvm/default/bin:$PATH
```

Bu tamamlandıktan sonra telemetriyi devre dışı bırakmalı ve her şeyin yolunda olduğunu kontrol etmelisiniz:

```sh
flutter --disable-analytics
dart --disable-analytics
flutter doctor -v
```
Bazı kontroller başarısız olsa da sorun değil, genellikle de öyle olur; önemli olan, kullanmayı düşündüğünüz ortama ait kontrolün, yani `Xcode` kontrolünün başarılı olmasıdır. Sorunlar bildirilirse, devam etmeden önce bunları giderin.

Flutter çalışır hale geldiğinde, Rust ile Flutter'ı birbirine bağlayan "köprüyü" kurma zamanı gelmiştir. Diğer her şeyle birlikte çalışması gereken bir başka sürüm daha var; bu örnekte `1.80.1` kullanıyoruz:

```sh
cargo install flutter_rust_bridge_codegen --version "1.80.1" --features "uuid"
```

## Derleme

`rustdesk` klasöründen derleyin. Sciter sürümünü şu şekilde derleyin:

```sh
python3 ./build.py
```

Flutter sürümünü şu şekilde derleyin:
```sh
flutter_rust_bridge_codegen --rust-input ./src/flutter_ffi.rs --dart-output ./flutter/lib/generated_bridge.dart --c-output ./flutter/macos/Runner/bridge_generated.h
python3 ./build.py --flutter
```
Her şey yolunda giderse, artık `rustdesk` klasörünüzde kuruma hazır bir `dmg` dosyanız olması gerekir.

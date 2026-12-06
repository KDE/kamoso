# <img src="icons/sc-apps-kamoso.svg"/> Kamoso
Kamoso is a simple and friendly application to take photos and videos using your webcam and apply various camera effects.

## Get it
<a href="https://flathub.org/en/apps/org.kde.kamoso"><img width="190px" src="https://flathub.org/assets/badges/flathub-badge-en.png"></a><br/>
Also available through most package managers.

## Building Kamoso
#### With kde-builder
The most well-supported way to build KDE applications is through kde-builder. To build with it and run Kamoso, run these commands:
```
# Build
kde-builder kamoso
# Run
kde-builder --run kamoso
```

#### With CMake

Kamoso can also be built manually and installed locally using CMake by running these commands:
```
# Build
cmake -B build/ --install-prefix ~/.local
cmake --build build/ --parallel
cmake --install build/
# Run
kamoso
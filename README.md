<!-- header:start -->
<h1 align="center">OpenPano</h1>

<p align="center">
  <a href="https://redzikowski.com/portfolio/openpano"><img src="docs/readme/icon.png" alt="OpenPano" width="128" height="128"></a>
</p>

<p align="center">
  <strong>Profesjonalne łączenie zdjęć w panoramy, także z plików RAW, z wynikiem w liniowym DNG.</strong><br>
  <em>Professional panorama stitching, RAW files included, with output to linear DNG.</em>
</p>

<p align="center">
  <a href="https://redzikowski.com/portfolio/openpano"><img alt="download" src="https://img.shields.io/github/v/release/BlackSingularities/OpenPano?label=download&color=fe7d37&filter=v*"></a>
  <a href="https://buycoffee.to/adamredzikowski"><img alt="support buycoffee.to" src="https://img.shields.io/badge/support-buycoffee.to-ff5f5f"></a>
  <a href="https://paypal.me/AdamRedzikowski"><img alt="support PayPal" src="https://img.shields.io/badge/support-PayPal-0070ba"></a>
  <img alt="Windows 10+" src="https://img.shields.io/badge/Windows-10%2B-0078D4">
  <img alt="Android 8+" src="https://img.shields.io/badge/Android-8%2B-34A853">
  <img alt="iPhone & iPad" src="https://img.shields.io/badge/iPhone%20%26%20iPad-iOS%2015%2B-555555">
</p>

<p align="center">
  <img src="docs/readme/screenshot-1.webp" alt="Panorama złożona z pięciu zdjęć, jakość dopasowania 100/100" width="860">
</p>
<!-- header:end -->

## 🇵🇱 Po polsku

OpenPano łączy serie zdjęć w panoramy: sferyczne 360°×180°, cylindryczne, prostoliniowe, Panini, „małą planetę” i inne. Silnik jest napisany w Ruście, a nowoczesny interfejs w Tauri 2 + Svelte. Podgląd renderuje karta graficzna (WebGL), więc obracanie i zmiana projekcji działają płynnie w czasie rzeczywistym. Interfejs jest po polsku i angielsku, z podpowiedziami przy każdej opcji.

### Możliwości
- **Pliki wejściowe:** JPEG, TIFF, PNG, WebP, BMP oraz **RAW**: ARW, NEF, CR2, DNG, RAF, ORF, RW2, PEF, SRW, 3FR, IIQ i inne (obsługiwane przez rawloader; CR3 nie jest obsługiwany).
- **Wynik:** z plików RAW powstaje **liniowy DNG** (16-bit float, z zachowanym zakresem tonalnym, do dalszej obróbki w Lightroomie/Camera Raw). Z pozostałych plików powstaje **JPEG**. Można też wybrać ręcznie TIFF 16-bit lub PNG 16-bit, opcjonalnie z przezroczystym tłem.
- **11 projekcji:** sferyczna (equirectangular), cylindryczna, Mercator, prostoliniowa, Panini, rybie oko, stereograficzna, mała planeta, ortograficzna, poprzeczny Mercator (panoramy pionowe), sinusoidalna.
- **Obiektywy:** prostoliniowe i rybie oko (równoodległościowe, równopowierzchniowe, stereograficzne), także z okrągłym kadrem.
- **Automatyczne dopasowanie:**
  - wykrywanie punktów charakterystycznych ORB w wielu skalach,
  - RANSAC,
  - drzewo rozpinające i bundle adjustment (Levenberg–Marquardt) obrotów i ogniskowej,
  - ogniskowa odczytywana z EXIF albo szacowana automatycznie.
- **Interaktywny widok:**
  - przeciąganie panoramy (chwycony punkt podąża za kursorem),
  - panel nawigacji na ekranie (przytrzymaj, aby płynnie obracać),
  - narzędzia: ustaw środek, wypoziomuj horyzont, wyprostuj pion,
  - obrót o 90°/180° i odbicia,
  - kadrowanie myszą,
  - cofnij/ponów, siatka i obrysy zdjęć.
- **Projekcja automatyczna** (domyślnie): program sam dobiera projekcję do zasięgu panoramy.
- **Prostowanie horyzontu.**
- **Korekcja fotometryczna:** wyrównanie ekspozycji, balansu kolorów i usuwanie winietowania.
- **Mieszanie wielopasmowe** (piramidy Laplace'a) z **inteligentnymi szwami** (graph-cut). Szew omija poruszające się obiekty i paralaksę, więc nie ma „duchów”.
- **Korekcja dystorsji obiektywu** (k1, k2) liczona automatycznie oraz odporne wyznaczanie kąta widzenia bez EXIF.
- **Płynny szew 360°:** mieszanie przechodzi przez granicę ±180° bez widocznego łączenia.
- **Mozaiki z kafelków:** tryb „Mozaika (kafelki)” (CLI: `--flat`) skleja płaskie kawałki – zdjęcia satelitarne, kafelki mapy, skany, zrzuty ekranu – przesuwając je bez perspektywy i zniekształceń.
- **Ocena jakości dopasowania** (0–100). Gdy jest słaba albo któreś zdjęcie się nie połączy, program proponuje **ręczne punkty kontrolne** w edytorze par zdjęć.
- **Kadrowanie** automatyczne (największy prostokąt bez pustych obszarów) lub ręczne.
- **Metadane GPano** dla panoram 360°: Google Photos, Facebook i przeglądarki VR rozpoznają je automatycznie.
- **Tryb wiersza poleceń** do pracy wsadowej.

### Instalacja
Pobierz z [Releases](https://github.com/BlackSingularities/OpenPano/releases/latest):
- **Windows:** `OpenPano-x.y.z-setup-x64.exe` (instalator PL/EN; aktualizacja instaluje się w tym samym miejscu, w Program Files),
- **Android:** `OpenPano-x.y.z-android.apk` (Android 8.0+). Otwórz plik i zezwól na instalację z tego źródła,
- **iOS:** `OpenPano-x.y.z-ios-unsigned.ipa`. Plik nie jest podpisany (wymaga to konta Apple Developer); zainstaluj go przez AltStore lub Sideloadly, które podpiszą go Twoim Apple ID.

### Motywy
- **Telefon:** ciemny (AMOLED) i jasny.
- **Komputer:** ciemny, jasny, szary, klasyczny (grafit + pomarańcz) oraz dowolny kolor RGB. Tekst i ikony automatycznie przełączają się na czarne lub białe dla kontrastu.

### Jak używać
1. Dodaj zdjęcia (przycisk albo przeciągnij pliki/folder do okna).
2. Kliknij **Dopasuj zdjęcia**.
3. Wybierz projekcję. Podgląd odświeża się na bieżąco, a przeciągając go zmienisz kierunek widoku.
4. Kliknij **Renderuj i zapisz…**.

Wskazówka: zdjęcia powinny nachodzić na siebie w 20–40%. Jeśli w zdjęciach nie ma danych EXIF, ustaw ręcznie kąt widzenia.

---

## 🇬🇧 English

OpenPano stitches photo series into panoramas: spherical 360°×180°, cylindrical, rectilinear, Panini, little planet and more. The engine is written in Rust and the modern UI uses Tauri 2 + Svelte with a GPU (WebGL) real-time preview. Polish/English interface with tooltips for every option.

### Features
- **Input:** JPEG, TIFF, PNG, WebP, BMP and **RAW**: ARW, NEF, CR2, DNG, RAF, ORF, RW2, PEF, SRW, 3FR, IIQ… (CR3 is not supported).
- **Output:** **linear DNG** (16-bit float, keeps highlight headroom) when the sources are RAW, **JPEG** otherwise. You can also pick TIFF/PNG 16-bit, optionally with transparency.
- **11 projections**, rectilinear and fisheye lens models (including circular fisheye).
- **Alignment:** ORB features, RANSAC, maximum spanning tree and Levenberg–Marquardt bundle adjustment. Focal length comes from EXIF or is estimated automatically.
- **Flat mosaics:** “Mosaic (tiles)” mode (CLI: `--flat`) joins flat pieces – satellite images, map tiles, scans, screenshots – by shifting them, with no perspective or distortion.
- **Horizon levelling**, plus interactive yaw/pitch/roll.
- **Exposure, colour and vignetting compensation**; multi-band blending; automatic or manual crop.
- **GPano XMP metadata** for 360° viewers.
- **Command line mode.**

### Command line
```
openpano --cli -p equirectangular --full-sphere -o pano.jpg C:\photos\set1
openpano --cli -p cylindrical --scale 50 -o pano.dng *.ARW
openpano --help
```

### Building
Requirements: Rust, Node.js 22.
```
npm ci
npx tauri build
```
Releases are built by GitHub Actions: pushing a `v*` tag produces the NSIS installer (Polish/English, per-machine install).

## License
GPL-3.0-or-later.

---

<a href="https://buycoffee.to/adamredzikowski" target="_blank"><img src="https://buycoffee.to/static/img/share/share-button-dark--pl.png" style="width: 351px; height: 92px" width="351" height="92" alt="Postaw kawę dla adamredzikowski na buycoffee.to"></a>
<a href="https://paypal.me/AdamRedzikowski" target="_blank"><img src="https://img.shields.io/badge/PayPal-Wesprzyj%20przez%20PayPal-0070ba?style=for-the-badge&logo=paypal&logoColor=white" height="46" alt="Wesprzyj przez PayPal"></a>

## Plakaty

<!-- posters:start -->
<p align="center">
  <img src="docs/posters/windows.png" alt="OpenPano – Windows" width="460">
</p>

<p align="center"><a href="https://redzikowski.com/portfolio/openpano">redzikowski.com/portfolio/openpano</a></p>
<!-- posters:end -->

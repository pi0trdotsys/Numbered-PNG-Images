<div align="center">

# Numbered PNG Images

**Dwadzieścia ponumerowanych obrazów do testowania przesyłania plików: od razu widać, który trafił w które miejsce.**

[🇬🇧 English](README.md) · 🇵🇱 Polski

[![CI](https://github.com/pi0trdotsys/Numbered-PNG-Images/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/Numbered-PNG-Images/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/pi0trdotsys/Numbered-PNG-Images)](https://github.com/pi0trdotsys/Numbered-PNG-Images/releases/latest)
[![License](https://img.shields.io/github/license/pi0trdotsys/Numbered-PNG-Images)](LICENSE)

[**Pobierz**](https://github.com/pi0trdotsys/Numbered-PNG-Images/releases/latest) · [Zgłoś problem](https://github.com/pi0trdotsys/Numbered-PNG-Images/issues)

</div>

Gdy testujesz galerię, kartę produktu albo CMS na przypadkowych zdjęciach, trudno zauważyć, że dwa z nich zamieniły się miejscami albo któregoś brakuje. Te obrazy mają numer i nazwę pliku wpisane w sam obrazek, więc kolejność widać na pierwszy rzut oka. Powstały z myślą o testerach oprogramowania i nadają się do testów ręcznych i automatycznych.

## Zrzuty ekranu

| `Number1.png` | `Number2.png` | `Number3.png` | `Number20.png` |
|:---:|:---:|:---:|:---:|
| <img src="Number1.png" width="180" alt="Biała liczba 1 na ciemnej szachownicy, pod nią nazwa pliku Number1.png"> | <img src="Number2.png" width="180" alt="Biała liczba 2 na ciemnej szachownicy, pod nią nazwa pliku Number2.png"> | <img src="Number3.png" width="180" alt="Biała liczba 3 na ciemnej szachownicy, pod nią nazwa pliku Number3.png"> | <img src="Number20.png" width="180" alt="Biała liczba 20 na ciemnej szachownicy, pod nią nazwa pliku Number20.png"> |

## Funkcje

- **20 obrazów w serii:** od `Number1.png` do `Number20.png`, bez luk.
- **Łatwo je rozróżnić:** duża liczba i nazwa pliku są częścią każdego obrazu, więc zła kolejność lub powtórka rzuca się w oczy.
- **Trochę różne wymiary:** od 512 do 548 px szerokości i od 498 do 526 px wysokości, więc widać, jak układ strony radzi sobie z obrazami, które nie są identyczne.
- **Małe pliki:** od ok. 120 do 330 KB każdy, razem 4 MB, więc przesłanie wszystkich nie trwa długo.
- **Do każdego systemu, który przyjmuje obrazy:** CMS-a, sklepu internetowego albo własnego formularza.

## Jak zacząć

Pobierz archiwum z [najnowszego wydania](https://github.com/pi0trdotsys/Numbered-PNG-Images/releases/latest) albo sklonuj repozytorium:

```bash
git clone https://github.com/pi0trdotsys/Numbered-PNG-Images.git
```

Potem użyj plików `Number*.png` w testach. Pojedynczy plik jest też dostępny pod stałym adresem, na przykład `https://raw.githubusercontent.com/pi0trdotsys/Numbered-PNG-Images/main/Number1.png`.

## Technologie

Zwykłe obrazy PNG. Nie ma tu kodu ani niczego do budowania.

## Dla deweloperów

GitHub Actions sprawdza w każdym pull requeście, czy w serii nie ma luk i czy każdy plik jest poprawnym obrazem PNG. Nowy obraz powinien mieć w nazwie następny numer: `Number21.png`.

## Status projektu

Stabilny, zmiany są rzadkie. Szachownica w tle jest częścią obrazu: pliki nie są przezroczyste, więc nie nadają się do testowania przezroczystości.

## Licencja

MIT, zobacz [LICENSE](LICENSE).

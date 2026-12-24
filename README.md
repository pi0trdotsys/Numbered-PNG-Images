<div align="center">

# Numbered PNG Images

**Twenty numbered pictures for testing image uploads, so you always see which file ended up where.**

🇬🇧 English · [🇵🇱 Polski](README.pl.md)

[![CI](https://github.com/pi0trdotsys/Numbered-PNG-Images/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/Numbered-PNG-Images/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/pi0trdotsys/Numbered-PNG-Images)](https://github.com/pi0trdotsys/Numbered-PNG-Images/releases/latest)
[![License](https://img.shields.io/github/license/pi0trdotsys/Numbered-PNG-Images)](LICENSE)

[**Download**](https://github.com/pi0trdotsys/Numbered-PNG-Images/releases/latest) · [Report a problem](https://github.com/pi0trdotsys/Numbered-PNG-Images/issues)

</div>

When you test a gallery, a product page or a CMS, random photos make it hard to notice that two images were swapped or one is missing. These placeholders carry their number and file name in the picture itself, so the order is visible at a glance. They are meant for software testers and work in both manual and automated tests.

## Screenshots

| `Number1.png` | `Number2.png` | `Number3.png` | `Number20.png` |
|:---:|:---:|:---:|:---:|
| <img src="Number1.png" width="180" alt="White number 1 on a dark checkerboard with the file name Number1.png below"> | <img src="Number2.png" width="180" alt="White number 2 on a dark checkerboard with the file name Number2.png below"> | <img src="Number3.png" width="180" alt="White number 3 on a dark checkerboard with the file name Number3.png below"> | <img src="Number20.png" width="180" alt="White number 20 on a dark checkerboard with the file name Number20.png below"> |

## Features

- **20 images in a series:** `Number1.png` to `Number20.png`, without gaps.
- **Easy to tell apart:** a large number and the file name are part of every picture, so a wrong order or a duplicate stands out.
- **Slightly different sizes:** from 512 to 548 px wide and from 498 to 526 px high, which shows how a layout handles images that are not identical.
- **Small files:** about 120 to 330 KB each and 4 MB for the whole set, so uploading all of them stays quick.
- **For any system that accepts images:** a CMS, an online store or your own upload form.

## Getting started

Download the archive from the [latest release](https://github.com/pi0trdotsys/Numbered-PNG-Images/releases/latest) or clone the repository:

```bash
git clone https://github.com/pi0trdotsys/Numbered-PNG-Images.git
```

Then use the `Number*.png` files as test uploads. A single file is also available under a direct address, for example `https://raw.githubusercontent.com/pi0trdotsys/Numbered-PNG-Images/main/Number1.png`.

## Tech stack

Plain PNG images. There is no code and nothing to build.

## Development

GitHub Actions checks on every pull request that the series has no gaps and that each file is a valid PNG. To add an image, use the next number in the name: `Number21.png`.

## Project status

Stable, with low activity. The checkerboard in the background is part of the picture: the images are not transparent, so they are not suited to testing transparency.

## License

MIT, see [LICENSE](LICENSE).

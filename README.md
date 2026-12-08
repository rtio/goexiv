# Goexiv

![GitHub](https://img.shields.io/github/license/rtio/goexiv)
![Build & Test Status](https://github.com/rtio/goexiv/actions/workflows/go.yml/badge.svg)
[![codecov](https://codecov.io/gh/rtio/goexiv/branch/master/graph/badge.svg?token=GG70LUCXAD)](https://codecov.io/gh/rtio/goexiv)

## Go bindings for exiv2 (http://www.exiv2.org)

The library allows reading and writing EXIF and IPTC metadata to/from JPG, WEBP, and PNG images.

It is based on https://github.com/abustany/goexiv and https://github.com/gitschneider/goexiv with support added for writing the metadata and various bugfixes.

Библиотека для записи и чтения метаданных EXIF и IPTC в изображениях формата JPG, WEBP и PNG.
Основана на https://github.com/abustany/goexiv и https://github.com/gitschneider/goexiv с добавленной фукнциональностью для записи метаданных и исправлением ошибок.

## Requirements

Go 1.18 or later with cgo enabled and [libexiv2](https://www.exiv2.org) 0.27 are required. CI builds and tests against 0.27.7. The C++ API used by these bindings changed in 0.28.

On Ubuntu, libexiv2 can be installed from the package manager (`sudo apt install libexiv2-dev`), but there is no guarantee it comes with the version needed.
So it is safer to install it manually:

* Download and unpack the [Exiv2 0.27.7 source release](https://github.com/Exiv2/exiv2/releases/tag/v0.27.7).
* Install the library (the steps are taken from libexiv2 README):
    ```
    mkdir build && cd build
    cmake .. -DCMAKE_BUILD_TYPE=Release
    cmake --build .
    sudo make install
    sudo ldconfig
    ```
* It may be needed to set the following variable: `export PKG_CONFIG_PATH=/usr/local/lib64/pkgconfig`

Now the Go code in this project can interface with the libexiv2 library.

The installation process for other operating systems should be similar.

## Usage

Basic usage:

```
import (
    "fmt"
    "runtime"

    "github.com/rtio/goexiv"
)

// Open an image from disk
goexivImg, err := goexiv.Open("/path/to/image.jpg")
if err != nil {
    return err
}

// Load existing metadata so the writes preserve other tags.
if err := goexivImg.ReadMetadata(); err != nil {
    return err
}

// Write an EXIF comment
err = goexivImg.SetMetadataString(goexiv.EXIF, "Exif.Photo.UserComment", "A comment. Might be a JSON string. Можно писать и по-русски!")
if err != nil {
    return err
}

// Write an EXIF short integer
err = goexivImg.SetMetadataShort(goexiv.EXIF, "Exif.Photo.ExposureProgram", "2")
if err != nil {
    return err
}

// Read an EXIF comment
userComment, err := goexivImg.GetExifData().GetString("Exif.Photo.UserComment")
if err != nil {
    return err
}

fmt.Println(userComment)
// "A comment. Might be a JSON string. Можно писать и по-русски!"

// Keep the image alive until the metadata read has finished.
runtime.KeepAlive(goexivImg)
```

Changing the image metadata in memory and returning the updated image (an approach fit for a web service):

```
// Say we have an image in memory: var img []byte
goexivImg, err := goexiv.OpenBytes(img)
if err != nil {
    return err
}

// Load existing metadata so the write preserves other tags.
if err := goexivImg.ReadMetadata(); err != nil {
    return err
}

// Write an IPTC comment
err = goexivImg.SetMetadataString(goexiv.IPTC, "Iptc.Application2.Caption", "A comment. Might be a JSON string.")
if err != nil {
    return err
}

// Get back the modified image, so it can now be further processed (e.g. sent over the network)
img = goexivImg.GetBytes()
```

Retrieving all metadata keys and values:

```
img.ReadMetadata()
// map[string]string
exif := img.GetExifData().AllTags()

// map[string]string
iptc := img.GetIptcData().AllTags()
```

A complete image processing workflow in Go can be organized with the following additional libraries:

* https://github.com/kolesa-team/go-webp - Go bindings for libwebp to process WEBP images
* https://github.com/lEx0/go-libjpeg-nrgba - Go bindings for libjpeg-turbo, a fast JPEG processing library.
* https://github.com/disintegration/imaging - a generic Go library for working with images (covers many formats, but is not as fast as the libraries above, so it can be used as a fallback for PNG and GIF)

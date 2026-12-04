# ocr-demo

Web page that reads Spanish text from a cropped part of an image, using Tesseract OCR on the server.

![Public](https://img.shields.io/badge/visibility-public-green) ![Node.js](https://img.shields.io/badge/Node.js-Express-339933) ![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)

## What it is

A proof of concept for digitizing Chilean paper documents:

1. Pick an image of a document in the browser.
2. Select the area to read with the mouse and press **Cortar** (crop). The crop happens in the
   browser, on a canvas.
3. Press **Leer** (read). The cropped image is posted to `/calculate`, where
   [Tesseract.js](https://tesseract.projectnaptha.com/) recognizes it with the Spanish model.
4. The recognized text is shown under the buttons.

Before answering, the server fixes a few words the OCR kept misreading on the test document
(`Nonbre` to `Nombre`, `Mas::u11` to `Masculino`, and so on), so the demo is tuned to that
document rather than general purpose.

## Stack

- Node.js + [Express](https://expressjs.com/), with `express-fileupload` for the image upload
- [Tesseract.js](https://github.com/naptha/tesseract.js) 1 (OCR, Spanish)
- Bootstrap 3.3.7 (from the cdnjs CDN), jQuery 1.12 and [Jcrop](https://github.com/tapmodo/Jcrop)
  for the cropping UI

## Getting started

Written for the Node.js of 2017 and not tested on current versions.

```bash
npm install
node server.js   # http://localhost:3000
```

The page calls the API at `http://localhost:3000`, so it only works on that port. Each upload is
saved as `tttttttt.jpg` in the project folder before it is read. `spa.traineddata` is the Spanish
language data for Tesseract, kept next to the server.

## History

Built in November 2017 as a demo of reading data from scanned Chilean documents in the browser.

## Status

Unmaintained; kept as an archive of the demo.

## License

[Apache 2.0](LICENSE.md). Jcrop, in `public/jcrop`, keeps its own MIT license.

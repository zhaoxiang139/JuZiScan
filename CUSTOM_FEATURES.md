# JuZiScan custom build — feature changes

This source tree extends the uploaded JuZiScan project. Image processing is performed on-device.

## ID-card scanning

- Eight selectable looks: 原图、证件增强、文字增强、去杂质、去阴影、增亮、去屏纹、灰度。
- The selected look is applied to the corrected source image; switching looks does not overwrite the original capture.
- Edge review is shared with document scanning: 自动框选、全部范围、manual four-corner adjustment, rotation, and 确定.
- Captured card pages expose per-page rotation, replacement, and deletion.
- Existing ID-card layouts and A4 front/back composition are retained.

## Ordinary document scanning

- Seven selectable looks: 原图、证件票据、增亮、去杂质、文字增强、灰度、增强.
- Selecting a look reprocesses all pages from their source captures.
- Existing multi-page capture, page reorder, crop/edge review, replace/delete, OCR, and export workflows are retained.

## PDF and other JuZiScan tools

- PDF export now uses A4 page proportions (portrait or landscape) and fits the page image without stretching.
- Image-to-PDF can import multiple existing PDF files and combine their rendered pages into one new PDF. Imported PDFs are rasterized locally (up to 20 pages per selected PDF); selectable text and vector content are not preserved.
- Existing JuZiScan features remain in the project, including OCR, ID-card A4 layouts, image-to-PDF, image compression, long-image stitching, QR tools, Wi-Fi transfer, watermarking, history, and export/share/print.

## Build

Use Android Studio with JDK 17+ and Android SDK matching the project's compileSdk configuration, then run `:app:assembleDebug`.
A GitHub Actions workflow is included at `.github/workflows/build-apk.yml` for a manual cloud build after this source tree is uploaded to a GitHub repository.

## Build validation note

The source was syntax-checked, but an APK could not be compiled in the current environment because it has no Android SDK and cannot download the Gradle distribution. Run the build workflow or Android Studio to perform the full Android compilation and device test before relying on the APK.

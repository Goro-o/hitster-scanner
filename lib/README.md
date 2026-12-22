# 同梱ライブラリ

ブラウザに QR 読み取り機能（BarcodeDetector）が無い端末（iPhone の Safari / Chrome、Firefox など）で、
代わりに QR を読むためのファイル。Android の Chrome など内蔵の機能がある端末では読み込まれない。

| ファイル | 元のパッケージ | ライセンス |
|---|---|---|
| `barcode-detector.js` | npm `barcode-detector` 3.2.6 の `dist/iife/ponyfill.js` | MIT |
| `zxing_reader.wasm` | npm `zxing-wasm` 3.1.9 の `dist/reader/zxing_reader.wasm`（中身は zxing-cpp） | MIT（zxing-cpp は Apache-2.0） |

どちらも中身は変更していない。2 つは対になっているので、更新するときは必ず同時に差し替える
（`barcode-detector.js` が、対応する wasm のバージョンとハッシュを内部に持っている）。

外部の配信サーバーから読み込まずに同梱しているのは、遊んでいる最中に外部サーバーの不調で
読み取りが止まらないようにするためと、ログイン情報を扱うページに外部のスクリプトを入れないため。

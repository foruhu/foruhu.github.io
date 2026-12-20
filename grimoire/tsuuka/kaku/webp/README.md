# WebPにする部品

「記録を書く」のページで、通過報告の画像をWebPにするための部品です。
ブラウザ（iPhoneのSafariなど）が自分でWebPを書き出せないときだけ読み込みます。

- webp_enc.js / webp_enc.wasm：@jsquash/webp 1.5.0 の codec/enc から（もとは Google の Squoosh と libwebp）
- ライセンス：Apache License 2.0（LICENSE）

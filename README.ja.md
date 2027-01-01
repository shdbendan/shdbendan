<p align="center">
  <picture>
    <source media="(max-width: 540px)" srcset="./assets/cover-small.png">
    <img src="./assets/cover.png" width="100%" alt="bendan · 春のよりみち。桜の下でほほえむ青い髪の女の子と、海沿いを走るピンクの電車。">
  </picture>
</p>

<p align="center">
  <strong>こんにちは、bendan（撒谎的笨蛋）です。</strong><br>
  配信機材やネットワークをいじったり、自分のサーバーでサービスを動かしたりしています。<br>
  ちょっとした不便を解消するために作ったツールを、ソースコードと一緒に公開しています。
</p>

<p align="center">
  <a href="https://github.com/shdbendan">@shdbendan</a> · <a href="https://github.com/shdbendan?tab=repositories">リポジトリ</a> · <a href="mailto:love@cherish.pub">メール</a><br>
  <a href="./README.md" lang="en" hreflang="en">English</a> · <a href="./README.zh-CN.md" lang="zh-CN" hreflang="zh-CN">中文</a>
</p>

## <img src="./assets/camera.svg" width="29" align="absmiddle" alt=""> GPU Encoder Bridge

**ゲームはグラボで動かして、配信のエンコードだけ内蔵 GPU に任せられないかな？**

そう思って作ったのが、この OBS プラグインです。エンコーダー一覧から、使いたい AMD GPU を名前で選べます。

<p align="center">
  <a href="https://github.com/shdbendan/obs-gpu-encoder"><img src="./assets/bridge.svg" width="100%" alt="構成例。RX 9060 XT で描画し、Ryzen 7 9700X の内蔵 GPU で映像をエンコードして、OBS から配信します。"></a>
</p>

最初に試した構成では、ゲームと OBS の描画を **RX 9060 XT** に、映像のエンコードを **Ryzen 7 9700X の内蔵 GPU** に任せました。あとはいつもどおり、OBS から配信します。

`Windows x64` `OBS 33.x` `AMD AMF`

**[安定版をダウンロード](https://github.com/shdbendan/obs-gpu-encoder/releases/latest)** · [リリース一覧](https://github.com/shdbendan/obs-gpu-encoder/releases) · [使い方](https://github.com/shdbendan/obs-gpu-encoder/blob/main/docs/README.ja-JP.md) · [ソースコード](https://github.com/shdbendan/obs-gpu-encoder) · [開発に参加](https://github.com/shdbendan/obs-gpu-encoder/blob/main/CONTRIBUTING.md)

## <img src="./assets/diary.svg" width="29" align="absmiddle" alt=""> 以前作ったもの

ChatGPT 3.5 を使って、2 通りの方法で自分のホームページを作ってみました。

- **[GitHub プロフィール用テンプレート](https://github.com/shdbendan/Homepage)** · 通常版とアニメ風の 2 種類の README を用意しました。
- **[個人サイト](https://github.com/shdbendan/personal-homepage)** · ページ全体を 1 つの HTML ファイルにまとめました。

<p align="center">
  <img src="./assets/farewell.png" width="102" alt="電車の窓から手を振る青い髪の女の子。"><br>
  <sub>見に来てくれてありがとう。またね！</sub>
</p>

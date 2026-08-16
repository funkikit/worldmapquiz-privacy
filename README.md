# worldmapquiz-privacy

iOS/Android アプリ「世界地図と世界遺産クイズ」のプライバシーポリシーを公開するためのリポジトリです。

公開URL: https://funkikit.github.io/worldmapquiz-privacy/

## 編集について

このリポジトリの `index.html` は**生成物です。直接編集しないでください。**

原本はアプリ本体のリポジトリにあります（`src/app/privacy.tsx`）。
アプリ内の表示と公開ページが食い違わないよう、次の手順で更新します。

```
# アプリ本体のリポジトリで
node scripts/build-privacy.mjs
# → public-privacy/index.html が再生成されるので、それをここへコピーして push
```

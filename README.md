# 通勤ラジオ プレーヤー

「通勤ラジオ」の音声を iPhone の Safari で聞くための Web アプリです。1つの HTML ファイルだけで動きます。

- 台本と音声は、非公開のリポジトリにあります。このリポジトリには、プログラムだけを置いています。
- 音声は、GitHub API で取得します。読み取り専用のトークンが必要です。

## 使い方

1. iPhone の Safari で `https://yupimaru-sikaku.github.io/commute-radio-player/` を開きます。
2. 右上の「設定」に、GitHub の読み取り専用トークンを貼り付けて保存します。トークンの作り方は次の節です。
3. 共有ボタン →「ホーム画面に追加」で、ホーム画面に置きます。
4. 開いて「再生」を押します。朝と夕方は、開いた時刻で自動で選ばれます(12時より前なら朝)。

## トークンの作り方

[新しい fine-grained トークンの画面](https://github.com/settings/personal-access-tokens/new)を開き、次のように設定します。

| 項目 | 設定 |
|---|---|
| Token name | `commute-radio-player` |
| Resource owner | `yupimaru-sikaku` |
| Expiration | Custom で1年後の日付 |
| Repository access | Only select repositories → `commute-radio` |
| Permissions | Repository permissions → Contents を Read-only |

作成したら、表示された `github_pat_` で始まる文字列をコピーして、Web アプリの「設定」に貼り付けます。期限の2週間前に、カレンダーで通知が来るようにしておきます。

## 保存するデータ

この端末のブラウザの中(localStorage)にだけ、次のものを保存します。外部には送りません。

- トークン(GitHub API を呼ぶときにだけ使う)
- 回ごとの再生位置(続きから聞くため)
- 再生の速度

Safari は、しばらく開かれていないサイトのデータを消すことがあります。消えたら、トークンを貼り直してください。

## 仕組み

| 取得するもの | 場所 |
|---|---|
| 音声の情報 | `commute-radio` の `audio` ブランチの `am.json` / `pm.json` |
| 音声 | 同じく `am.mp3` / `pm.mp3` |
| 声のクレジット | 同じく `voice.json` |
| 台本 | `commute-radio` の main ブランチの `latest/am.txt` / `pm.txt` |

- 音声は全部ダウンロードしてから再生します。ダウンロードが終われば、電波の悪い場所でも最後まで聞けます。
- ロック画面とイヤホンから、再生・一時停止・15秒戻る・15秒進むを操作できます(Media Session API)。
- 速度は 1.0〜2.0倍(0.25刻み)から選べます。

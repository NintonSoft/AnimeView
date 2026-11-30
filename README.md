# AnimeView

AnimeView は、NAS などに保存したアニメ・ドラマ・映画の動画ファイルを一覧にして、検索・再生する Windows 用のデスクトップアプリです。作者は NintonSoft です。

このリポジトリは、AnimeView の案内と連絡先のためのページです(プログラムのソースは置いていません)。

## しょぼいカレンダーの利用について

AnimeView は、利用者が手元に持っている話のサブタイトルと放送日を調べるために、[しょぼいカレンダー](https://cal.syoboi.jp/) のデータを取得します。

### 名乗り(User-Agent)

```
AnimeView/<バージョン> (+https://github.com/NintonSoft/AnimeView)
```

### 取得のしかた

- 利用者が画面で頼んだときだけ取得します。決まった時刻に、利用者全員がいっせいに取得することはしません。
- 取得するのは、利用者が選んだ作品に必要なデータだけです。HTML のページは読まず、案内されているデータ取得用の仕組みを使います。
- 通信は1本ずつ行い、前の応答を受け取ってから1秒以上あけて次を送ります。
- 取得した結果は手元に保存して使い回し、アプリを起動し直しても取り直しません。更新を確かめるときは、前回からの変更分(LastUpdate)だけを取得します。
- 429 が返ったときは取得をやめ、Retry-After があればそれに従います。うまくいかなかったときは、待つ時間を少しずつ延ばし、回数に上限を設けて、続けて失敗したら取得を止めます。
- 失敗しても、保存したデータは消しません。

## 連絡先

AnimeView についての連絡(しょぼいカレンダーの運営の方からのご連絡も含みます)は、このリポジトリの [Issues](https://github.com/NintonSoft/AnimeView/issues) にお書きください。

---

# AnimeView (English)

AnimeView is a Windows desktop app for browsing, searching and playing your own anime/drama/movie video files stored on a NAS. This repository only contains this information page.

AnimeView fetches episode titles and air dates from Syoboi Calendar (cal.syoboi.jp) only when the user requests it, one request at a time with at least 1 second between requests, caches the results, fetches only changes (LastUpdate), and honors HTTP 429 / Retry-After with backoff.

User-Agent: `AnimeView/<version> (+https://github.com/NintonSoft/AnimeView)`

Contact: please open an [issue](https://github.com/NintonSoft/AnimeView/issues).

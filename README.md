# キーボードの辞書

Android のキーボードアプリが、変換と英単語の予測に使う辞書です。アプリの中からダウンロードします。

| ファイル | 中身 | もとにしたデータ |
|---|---|---|
| japanese-*.zip | 日本語の辞書 | [Mozc](https://github.com/google/mozc) の辞書（IPAdic、沖縄辞書を含む） |
| loan-*.zip、spell-*.zip | カタカナ語を英語にする辞書、英単語の予測の辞書 | [UniDic](https://clrd.ninjal.ac.jp/unidic/)、[SCOWL](https://github.com/en-wl/wordlist)、[Google Books Ngram](https://storage.googleapis.com/books/ngrams/books/datasetsv3.html) |
| catalog.txt | 辞書の一覧と署名 | |

どの辞書も、もとのデータから抜き出し、アプリ用の形に加工しています。もとのデータの著作権表示と利用条件は [LICENSES.txt](LICENSES.txt) と、各 zip の中の license.txt にあります。

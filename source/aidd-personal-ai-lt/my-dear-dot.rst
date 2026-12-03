============================================================
私にはOpenAIのdotsがいいみたい
============================================================

〜技術的な興味深掘りの相棒として〜

:Event: 秘書・パーソナルエージェント活用事例LT会
:Presented: 2026/12/04 nikkie

.. 自己紹介？
    Museも使っています
    Devin Bots（脚注か） `Devin Ambassador <https://x.com/ftnext/status/2069459222040105357>`__

こんにちは！「にっきー」といいます
============================================================

* `Codex Ambassador (Tokyo) <https://nikkie-ftnext.hatenablog.com/entry/announcement-one-of-codex-ambassadors-tokyo>`__
* 機械学習エンジニア・Pythonをよく書きます

.. image:: ../_static/uzabase-white-logo.png

ChatGPT Plus以上の方？🙋
============================================================

dotsを試しましょう！！
---------------------------------------------------

.. raw:: html

    <blockquote class="twitter-tweet" data-lang="ja" data-align="center" data-dnt="true"><p lang="en" dir="ltr">Dots to Plus when???? When EU????

    Today!

    Dots are now rolling out to all Plus, Pro, Business, and Enterprise users, including in the EU, the UK, Iceland, Norway, Switzerland, and Liechtenstein.

    https://t.co/JcRt5SzilJ https://t.co/O6atIXZIne</p>&mdash; ChatGPT (@ChatGPT) <a href="https://x.com/ChatGPT/status/2128138256768528505?ref_src=twsrc%5Etfw">December 2, 2026</a></blockquote>
    <script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

.. _dot の始め方: https://learn.chatgpt.com/ja-JP/docs/dots/getting-started

`dot の始め方`_
============================================================

* 「*dot に使ってほしいアプリのプラグインを接続*」
* DevDay 2026直後、よく分からないまま **Gmail** や **Google Calendar** を接続

dots、やるじゃん（助けられた事例）
---------------------------------------------------

* 10月の `Codex Community Meetup – Tokyo <https://posfie.com/@ftnext/p/GKCzPmn>`__
* スライド確認を依頼されたが失念していたところ、私のdot「代わりに確認しておきました。何ページ目に誤植がありますよ」

公式動画「ChatGPT dots を解説！」
---------------------------------------------------

.. raw:: html

    <iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/Y5P9y5kR0Sc?si=JIFFZc4e7bBIjWbB" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

おすすめ：外見をペットから設定
---------------------------------------------------

.. raw:: html

    <blockquote class="twitter-tweet" data-lang="ja" data-align="center" data-dnt="true"><p lang="ja" dir="ltr">dotを担当アイドルの見た目にしている私からすると、
    ウィジェットにできるの、最高です！！！！
    （hatch-petしていたらdotにもできたんですよ） https://t.co/sVhD74bwHB</p>&mdash; nikkie(にっきー) / にっP (@ftnext) <a href="https://x.com/ftnext/status/2111274313206878391?ref_src=twsrc%5Etfw">October 17, 2026</a></blockquote>

1️⃣技術的な質問を重ねる日々
============================================================

* 普段ChatGPT（ChatやWork）にしている質問を、代わりにdotに送り始める
* 私の技術的な興味を *メモリ* に保存させようという狙い

.. WorkはGitHubnのURLを指定するとcloneしてソースコードを見てくれるっぽい

**PDF** を作らせよう！
---------------------------------------------------

* チャットだとdotからの回答が読みづらい。また、流れていく
* PDFで作らせてみたところ、私にはいい感じだった（後述の *スペース*）
* 全部読んでません。拾い読みしています

勉強会予習資料
---------------------------------------------------

TODO 予習資料の再現できるようにプロンプト聞く（この回を例に）

dotに作ってもらった予習PDF
---------------------------------------------------

.. image:: ../_static/aidd-personal-ai-lt/dot-pdfs.png

ChatGPT Space
---------------------------------------------------

* 「*ChatGPT 内のページ、アップロードしたファイル、その他の成果物をまとめて管理する場所*」（`ChatGPT Space 入門 <https://help.openai.com/ja-jp/articles/20001549-getting-started-with-space-in-chatgpt>`__）
* スペース：コンテンツをまとめる地
* *ページ* はコンテンツの一種。Notionをイメージください

.. ページからメンションもできます（12月になって機能もだいぶましになってきた）

2️⃣メルマガ積ん読問題
============================================================

* 毎週届くPython関連メルマガ、しかし読み切れない（ためがち...）
* dotに要約してもらおう！さらに、ナレッジベースのCosenseを耕してもらおう

dotsが扱えるマシン
---------------------------------------------------

* dotsは専用のマシン（ブラウザ）を持つ
* **ローカルPC** （例：このMac）もdotsに渡せる

ローカルPCの設定例
---------------------------------------------------

* メルマガから記事のURLをmarkitdownでテキスト化（dotのブラウザを使うときも）
* CerebrasがサーブするQwenのChat Completions APIを叩いて要約（simonw/llm）

Cosense読み書きenvironment
---------------------------------------------------

* `Codex cloudのenvironment <https://learn.chatgpt.com/ja-JP/docs/environments/cloud-environments>`__ を作成
* Cosense CLIをセットアップ
* dotにはCosenseへの読み書きではこのenvironmentを使うように指示

.. https://nikkie-ftnext.hatenablog.com/entry/openai-devday-2026-codex-cloud-publish-example-cosense-cli

.. （デフォルトの環境対応した）

dotでメルマガ自動要約
---------------------------------------------------

* Gmailへのメルマガ到着がトリガー
* ローカルPC（このMac）でメルマガの本文を要約
* 要約結果をCosenseに保存（Cosenseにあるページには追記）

.. ローカルPCのskillを参照させてるんだっけ？

.. （時間を見つけてenvironmentにしたい）

まとめ：技術的な興味深掘りの相棒、dots
============================================================

* 技術的な質問から始め、好みを覚えさせた。いい感じのサジェスト
* 勉強会予習資料（自動で作ってくれるととても嬉しいね）
* environmentを設定してナレッジベースを耕してもらう

DevDayの発表が **繋がって** います！
---------------------------------------------------

* dots
* ChatGPT Space（PDFの作成、ページからのdots呼び出し）
* Codex cloud environment

ご清聴ありがとうございました！
--------------------------------------------------

*dotsに目標を与えて始めましょう* （ドキュメントより）

.. ヘルプページが情報量多い
    ドキュメントよりも

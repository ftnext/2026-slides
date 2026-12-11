====================================================================================================
アイマスの担当アイドルの主演公演を機に、自作PythonパッケージをRustで書き直している話
====================================================================================================

アイマスの担当アイドルの主演公演を機に、自作PythonパッケージをRustで書き直している話
====================================================================================================

:Event: TechTAMA 2026 Conference
:Presented: 2026/12/13 nikkie

こんにちは！ **はいほー！**
============================================================

* *怪文書* を聴きに来ていただき、ありがとうございます
* **PythonパッケージをRustで作る話** です（技術的にはこれがすべて）

「趣味とエンジニアリングの思いがけない接点」
------------------------------------------------------------

* 聖蹟桜ヶ丘は、アイドルマスター シャイニーカラーズの聖地（開催に深く感謝）
* nikkieはアイドルマスター **ミリオンライブ！** を主軸にプロデューサー業に勤しんでいます
* ブランド＝プログラミング言語みたいなもの（雑）

ミリオンライブ！
------------------------------------------------------------

.. https://idolmaster-official.jp/about

* 2013年GREEでスタート「*笑って、悩んで、女の子たちは、もっと輝く*」
* 2017年〜 シアターデイズ（通称：ミリシタ。音ゲー）「劇場での日々」
* 主演公演を展開中

作業用BGMにいかがでしょう？
------------------------------------------------------------

.. raw:: html

    <iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/UfF610FGdDk?si=cXgiJNEN9AHlTnnD" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

.. TODO このスライドみたいにサブリミナル
    音ゲー9.5周年
    アイグラ まつりさん（アーケードモード）

担当：エミリー スチュアートさん
============================================================

.. TODO ビジュアル？（金髪ツインテール）

.. revealjs-break::
    :notitle:
    
.. raw:: html

    <iframe width="800" height="480" src="https://ftnext.github.io/2026-slides/engineers-anime/my-dear-emily-chang.html#/3"
        title="私の担当、エミリー スチュアートさん"></iframe>

1曲紹介：絵羽模様
------------------------------------------------------------

.. raw:: html

    <iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/tOoSj9NGkes?si=t_Ojcwee103Xp8Yi" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

.. https://www.youtube.com/playlist?list=PLsezBU1tkb0kuMs9X8VnO_E3yVJ4aKaMM

捧げたPythonパッケージemi-re
------------------------------------------------------------

.. https://nikkie-ftnext.hatenablog.com/entry/happy-birthday-emily-chang-2025-publish-emire-0.1.0

* https://pypi.org/project/emi-re/
* これまでに出会った印象深い **正規表現** を集めたPythonライブラリ
* エミリーさんの **帳面** をリスペクト

2026年9月 **主演公演**
------------------------------------------------------------

.. https://idolmaster-official.jp/live_event/million14th/information/

* 織々の花だより

徳川まつりさんと **ツイン** 主演公演
============================================================

* 夢咲くワンダーミラージュ
* わんだほー！まつり姫の☆プリンセスフェスタなのです♪

.. レポート https://www.famitsu.com/article/202609/88672

.. revealjs-break::
    :notitle:
    
.. raw:: html

    <iframe width="800" height="480" src="https://ftnext.github.io/2026-slides/engineers-anime/princess-matsuri-san.html#/2/1"
        title="徳川まつりさん"></iframe>

.. 9周年センター

2人はユニット活動実績あり
------------------------------------------------------------

.. raw:: html

    <iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/K8VduNfgB1Y?si=jOnrfxr1DJV0fs9N" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

maturin
------------------------------------------------------------

* Rustで書いたプログラムをPythonパッケージにできる（ビルドバックエンドの1つ）
* 徳川まつりさんは（ある1人から） *まつりん* と呼ばれています

**私のパッケージもツイン主演公演！**
------------------------------------------------------------

* emi-re（エミリー）をRustで書き直し
* maturin（まつりん）でPythonパッケージ化

※こことりわけ怪文書です

目次：アイマスの担当アイドルの主演公演を機に、自作PythonパッケージをRustで書き直している話
====================================================================================================

1. RustでPythonパッケージを書く仕組み
2. Rustの気づき
3. コーディングエージェント

RustでPythonパッケージを書く仕組み
============================================================

ビルドバックエンド maturin
（仕組みを最初に sampleproject-rs）
バイナリ / so
環境ごとにビルド

Rustの気づき
============================================================

* 文字列
* Result（2つ）

コーディングエージェントの使い方
============================================================

* 教材作成
* 面倒な実装を投げる（学習100%、ピンポイントで写経）

まとめ🌯アイマスの担当アイドルの主演公演を機に、自作PythonパッケージをRustで書き直している話
====================================================================================================

* 技術的なトピックに趣味を絡めて接点を作り楽しんでいる

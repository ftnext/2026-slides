================================================================================
お知らせ2点
================================================================================

セキュリティと12月のイベント

:Event: みんなのPython勉強会#124
:Presented: 2026/11/19 nikkie

PSFブログ
================================================================================

`How the Python ecosystem responded to the eMudhra intermediate compromise <https://pyfound.blogspot.com/2026/11/how-python-ecosystem-responded-to.html>`__

.. raw:: html

    <blockquote class="twitter-tweet" data-lang="ja" data-align="center" data-dnt="true"><p lang="en" dir="ltr">When the eMudhra Intermediate CA was compromised, the #Python ecosystem had to move fast.

    Within two days, fixes shipped for certifi, Python, pip, uv, sigstore, virtualenv, conda &amp; more, with PyPI and https://t.co/98hzBemAFp patched as well.

    Read how PSF #security staffing made the difference, and what’s next:
    https://t.co/F4ZEDL782C</p>&mdash; Python Software Foundation (@ThePSF) <a href="https://x.com/ThePSF/status/2118344256163037452?ref_src=twsrc%5Etfw">November 5, 2026</a></blockquote>
    <script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

📣Pythonのmicroバージョンを上げましょう
================================================================================

* major.minor.micro
* `3.15.2, 3.14.10, 3.13.18, 3.12.16, 3.11.18 <https://discuss.python.org/t/python-3-15-2-3-14-10-3-13-18-3-12-16-and-3-11-18-are-out/109678>`__ へ上げましょう

何が起きた？HTTP **S** （TLS）がピンチ！
================================================================================

* eMudhraというインドの中間認証局
* 管理する **秘密鍵** が、誰でも公開鍵から **容易に復元** できた
* 誰でもなりすませる！

https://emudhra.we-have-a-problem.com/

**ルート証明書バンドル** の更新🩹
------------------------------------------------------------

* サーバ証明書 - 中間証明書 - ルート証明書
* eMudhraの中間証明書の上位のルート証明書を無効化
* Pythonでは **certifi** が該当（2026.10.19）

Python 3.15.2等では
------------------------------------------------------------

* pip 26.2.2（certifi 2026.10.19を同梱）
* さらにeMudhraの中間証明書を **Pythonがブロック** （last resort＝最終手段）

先のブログを書いた **Seth Larson** さん
================================================================================

.. image:: ../_static/stapy-november/blog-seth.png

この冬 **来日** します！
------------------------------------------------------------

.. raw:: html

    <blockquote class="twitter-tweet" data-lang="ja" data-align="center" data-dnt="true"><p lang="ja" dir="ltr">PyCon mini Tokyo with PythonAsia conferenceの基調講演には、Seth Larson氏とMike Fiedler氏が登壇します。

    Seth氏は Python Software FoundationのSecurity Developer in Residenceとして、CPythonやPyPIをはじめとするさまざまなプロジェクトに関わり、Pythonエコシステム全体のセキュリティ向上に取り組んでいます。

    Mike氏は、30年以上にわたるソフトウェア・システム分野での経験を持ち、 Pythonコミュニティやオープンソースプロジェクトにも長く関わっています。 現在はPython Software FoundationのPyPI Safety and Security Engineerとして、 PyPIの安全性とセキュリティ向上に取り組んでいます。

    2026年12月12日（土）10:00～19:00
    会場提供：GMO インターネットグループ
    詳細・申し込み　https://t.co/ugP5EmJzUE

    Pythonエコシステムの安全を守るお二人のお話に、ぜひご注目ください!

    #pycontokyo_with_pao</p>&mdash; PyCon JP (@pyconjapan) <a href="https://x.com/pyconjapan/status/2118639641230508345?ref_src=twsrc%5Etfw">November 6, 2026</a></blockquote>
    <script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

PyCon mini Tokyo with PythonAsia conference
================================================================================

.. https://pyconjp.connpass.com/event/404336/

* 12/12(土)渋谷開催、参加費はランチ代相当🍱
* 日本とアジアのコミュニティの交流を目的としたPythonカンファレンス
* 日英2トラック、 **スピーカーが超豪華**

.. 翻訳アプリあり https://gihyo.jp/article/2026/11/pycontokyo-with-pao-speakers

.. revealjs-break::
    :notitle:

.. raw:: html

    <blockquote class="twitter-tweet" data-lang="ja" data-align="center" data-dnt="true"><p lang="ja" dir="ltr">渋谷でPythonを学べます！
    PyCon mini Tokyo with PythonAsia conference の登壇者が出そろっています🐍

    基調講演は PSF の Seth Larson さん・Mike Fiedler さん。
    CPython コア開発者、scikit-learn の生みの親、Apache Airflow の PMC など、12名がトークします。

    登壇者一覧👉 https://t.co/48V6LxZOAa
    申込👉 https://t.co/ugP5EmJzUE
    #pycontokyo_with_pao</p>&mdash; PyCon JP (@pyconjapan) <a href="https://x.com/pyconjapan/status/2121805055431246231?ref_src=twsrc%5Etfw">November 15, 2026</a></blockquote>
    <script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

私向けタイムテーブル（うちのdotによる）
------------------------------------------------------------

.. image:: ../_static/stapy-november/my-timetable.png
    :width: 70%

https://mini-tokyo.pycon.jp/ja/#speakers

.. revealjs-break::
    :notitle:

.. raw:: html

    <blockquote class="twitter-tweet" data-lang="ja" data-align="center" data-dnt="true"><p lang="ja" dir="ltr">ニュース「12/12開催「PyCon mini Tokyo with PythonAsia conference」お勧めのトークセッション」by @miki_mk___ , @tkoyama010 公開
    https://t.co/2hJBw21Eki</p>&mdash; gihyo.jp (@gihyojp) <a href="https://x.com/gihyojp/status/2118160590170423306?ref_src=twsrc%5Etfw">November 5, 2026</a></blockquote>
    <script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

イチオシ Donghee Na-san
------------------------------------------------------------

* CPython Core Developer
* Python Steering **Councilメンバー**
* Python 3.14でfree-thread Pythonの改善

.. 福岡来日時 https://nikkie-ftnext.hatenablog.com/entry/prepare-python-fukuoka-meetup-5-meet-donghee-na-san

📣師走はPyCon mini Tokyo with PythonAsia conferenceに行こう！
================================================================================

https://pyconjp.connpass.com/event/404336/

まとめ：お知らせ2点
================================================================================

* eMudhraの証明書事故への対応として、各自Python 3.15.2（など）に上げましょう
* 12/12(土) 渋谷で開催のPyCon mini Tokyo with PythonAsia conferenceで会おうぜ！

ご清聴ありがとうございました
------------------------------------------------------------

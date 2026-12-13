:ogp_title: orjsonがピンチ！☄️
:ogp_event_name: pycon-mini-tokyo
:ogp_slide_name: orjson
:ogp_description: PyCon mini Tokyo with PythonAsia conference LT
:ogp_image_name: pycon-mini-tokyo

============================================================
orjsonがピンチ！☄️
============================================================

:Event: PyCon mini Tokyo with PythonAsia conference LT
:Presented: 2026/12/12 nikkie

お前、誰よ？
============================================================

* nikkie (にっきー)・3月に **LiteLLMへの攻撃を踏み**、Pythonのセキュリティの話題を追っています（GMO Flatt Securityさん🫶）
* 🏃‍♂️ `PyCon US 2026 <https://youtu.be/KbwwcPFyDRo?si=vya3iDgwmVxg7Egn>`__ でも話しました！
* 🏃‍♂️ 毎-隔月online開催のstapy（`みんなのPython勉強会 <https://startpython.connpass.com/>`__）よろしくね [#scipy-data-2027]_

.. [#scipy-data-2027] 2027/1/30 `SciPyData2027 <https://scipydata.connpass.com/event/409627/>`__ もよろしくお願いします！

.. _orjson: https://github.com/ijl/orjson

`orjson`_
============================================================

* stdlib jsonよりserialization・deserializationが **高速** （`benchmark <https://github.com/ijl/orjson?tab=readme-ov-file#performance>`__）
* **NumPy** までサポート
* 🏃‍♂️ この後話す脆弱性の件は稲田さんのトークでも言及されました（``json.loads()`` の中で *bytes* に揃える）

.. revealjs-break::
    :notitle:

.. raw:: html

    <blockquote class="twitter-tweet" data-lang="ja" data-align="center" data-dnt="true"><p lang="en" dir="ltr">If you're using orjson, especially in a production application, and especially to parse any form of user-provided input, I strongly recommend migrating immediately.

    We're disclosing multiple critical vulnerabilities alongside Trail of Bits.

    https://t.co/zlFEPTkrd5</p>&mdash; Charlie Marsh (@charliermarsh) <a href="https://x.com/charliermarsh/status/2131108789428670564?ref_src=twsrc%5Etfw">December 10, 2026</a></blockquote>
    <script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

任意コード実行🙀
------------------------------------------------------------

:loads: JSON->Pythonオブジェクト。アプリが受け取る結果が変わり得る
:dumps: Pythonオブジェクト->JSON。任意コード実行につながり得る

Unpatched critical vulnerabilities in orjson
------------------------------------------------------------

* 少なくとも3.10.6以降、脆弱性公表時 **最新の3.13.0まで** 影響
* 移行先：stdlib json、pydantic_core、jiter（読み込みに限る）、 *meteorjson*

**コーディングエージェント** も手伝ってくれます
------------------------------------------------------------

* https://github.com/trailofbits/skills/tree/main/plugins/migrate-orjson-to-meteorjson
* 私は公表記事も合わせて渡す派

.. _meteorjson: https://github.com/trailofbits/meteorjson

`meteorjson`_ という選択肢を少しでも **理解** したい！
============================================================

    This is a temporary fork to help during the migration. Trail of Bits commits to a six-months maintance window, stopping May 31st 2027.

同じAPIだが、メンテ期間が半年限定

orjsonが直接の依存の場合
------------------------------------------------------------

* あなたのコード -> orjson
* 依存を **meteorjsonに置き換え** る

.. code-block:: diff

    -import orjson
    +import meteorjson as orjson

orjsonが推移的な依存の場合
------------------------------------------------------------

* あなたのコード -> 直接依存パッケージ -> orjson
* 直接依存パッケージがorjsonの依存を外していたら何もしないでOK
* 外していない場合は **meteorjson[orjson]** でインストール

``import orjson`` が ``meteorjson`` になる
------------------------------------------------------------

* orjson extraで **meteorjson-orjson** も入ってくる
* meteorjson-orjsonでimportをフック

.. code-block:: python

    >>> # uv run --python 3.15 --with 'meteorjson[orjson]' python
    >>> import orjson, meteorjson
    >>> orjson is meteorjson
    True

.. --with meteorjson --with orjson だとFalseとなる

まとめ🌯：orjsonがピンチ！☄️
============================================================

* Unpatched critical vulnerabilities in orjson
* 移行先のうちのmeteorjsonについてのぞいた

なやましやー
------------------------------------------------------------

* meteorjsonはimportを変えるだけで済むが、メンテが6ヶ月と時限的なフォーク
* orjson自体が修正される？（issueやpull requestを閉じている）
* pydantic_coreやjiterに書き換えざるを得ない？

Thank you for listening
============================================================

presented by sphinx-revealjs🫶

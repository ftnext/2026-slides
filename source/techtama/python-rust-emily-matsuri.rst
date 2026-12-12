====================================================================================================
アイマスの担当アイドルの主演公演を機に、自作PythonパッケージをRustで書き直している話
====================================================================================================

アイマスの担当アイドルの主演公演を機に、自作PythonパッケージをRustで書き直している話
====================================================================================================

:Event: TechTAMA 2026 Conference
:Presented: 2026/12/13 nikkie（にっP）

**はいほー！**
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

.. raw:: html

    <iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/tOoSj9NGkes?si=t_Ojcwee103Xp8Yi" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

.. https://www.youtube.com/playlist?list=PLsezBU1tkb0kuMs9X8VnO_E3yVJ4aKaMM

.. revealjs-break::
    :notitle:
    
.. raw:: html

    <iframe width="800" height="480" src="https://ftnext.github.io/2026-slides/engineers-anime/my-dear-emily-chang.html#/3"
        title="私の担当、エミリー スチュアートさん"></iframe>

捧げたPythonパッケージemi-re
------------------------------------------------------------

.. https://nikkie-ftnext.hatenablog.com/entry/happy-birthday-emily-chang-2025-publish-emire-0.1.0

* https://pypi.org/project/emi-re/
* これまでに出会った印象深い **正規表現** を集めたPythonライブラリ
* エミリーさんの **帳面** をリスペクト

例：markdownからJSONを抜き出し
------------------------------------------------------------

.. code-block:: pycon

    >>> import emire
    >>> emire.extract_json('''```json
    ... {
    ...   "foo": "bar"
    ... }
    ... ```''')
    '{\n  "foo": "bar"\n}'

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

1️⃣RustでPythonパッケージを書く仕組み
============================================================

* maturin（IMO：徳川まつりさん）
* PyO3（後ほど登場）

バイナリはPythonパッケージにできる
------------------------------------------------------------

.. code-block:: rust
    :caption: :file:`src/main.rs`

    fn main() {
        println!("Call your main application code here");
    }

.. code-block:: toml
    :caption: :file:`pyproject.toml`

    [build-system]
    requires = ["maturin>=1.8,<2.0"]
    build-backend = "maturin"

    [tool.maturin]
    bindings = "bin"

ただし **環境ごとのビルド** が必要
------------------------------------------------------------

* GitHub Actions（Ubuntu環境）で ``maturin build`` してPyPIに上げたら、macOSでは実行できず

.. code-block:: console

    % uvx --from sampleproject-rs sample
    × No solution found when resolving tool dependencies:
    ╰─▶ Because only sampleproject-rs==0.0.1 is available and
        sampleproject-rs==0.0.1 has no wheels with a matching platform tag
        (e.g., `macosx_14_0_arm64`), we can conclude that all versions of
        sampleproject-rs cannot be used.

Pythonからimportするために、PyO3
------------------------------------------------------------

.. code-block:: rust
    :caption: :file:`src/lib.rs`

    use pyo3::prelude::*;

    #[pyfunction]
    fn add_one(number: i32) -> i32 {
        number + 1
    }

    #[pymodule]
    mod sample {
        use super::*;

        #[pymodule]
        mod simple {
            #[pymodule_export]
            use super::add_one;
        }
    }

PyCon JP 2026より **Rust core** 化
------------------------------------------------------------

.. raw:: html

    <iframe class="speakerdeck-iframe" style="border: 0px; background: padding-box rgba(0, 0, 0, 0.1); margin: 0px; padding: 0px; border-radius: 6px; box-shadow: rgba(0, 0, 0, 0.2) 0px 5px 40px; width: 100%; height: auto; aspect-ratio: 560 / 315;" frameborder="0" src="https://speakerdeck.com/player/3290bcc244f1413b95de881166ee86f6" title="PyO3 で既存 Python 評価器を Rust core 化する ー wasm-bindgen でブラウザにも配るための設計" allowfullscreen="true" allow="web-share" data-ratio="1.7777777777777777"></iframe>

emi-reをRust core化
------------------------------------------------------------

.. code-block:: txt

    .
    ├── Cargo.toml  # workspace設定
    ├── pyproject.toml  # bindings-pyを見てPythonパッケージにする（maturin）
    ├── emire-core/  # Rust core
    │   ├── Cargo.toml
    │   └── src
    │       └── lib.rs
    └── bindings-py/  # emire-coreに依存 + PyO3

2️⃣Rustの気づき
============================================================

A. 文字列
B. ``?`` 演算子

🅰️markdownからJSON抜き出しのシグネチャ
============================================================

.. code-block:: rust

    pub fn extract_json(markdown: &str) -> Option<String> { }

    pub fn extract_json(markdown: &str) -> Option<&str> { }

引数の型は ``&str``
------------------------------------------------------------

.. code-block:: rust
   :caption: `引数としての文字列スライス <https://doc.rust-jp.rs/book-ja/ch04-03-slices.html#%E5%BC%95%E6%95%B0%E3%81%A8%E3%81%97%E3%81%A6%E3%81%AE%E6%96%87%E5%AD%97%E5%88%97%E3%82%B9%E3%83%A9%E3%82%A4%E3%82%B9>`__

   fn first_word(s: &str) -> &str {

.. code-block:: rust
   :caption: 「APIをより一般的で有益なものにできる」

   let word1 = first_word(&String::from("hello world"));  // Stringへの参照を渡す

   let word2 = first_word("hello world");   // 文字列リテラル（&str）を渡す

返り値の ``String`` と ``&str`` は何が違う？
------------------------------------------------------------

* ``String``：新しい文字列を **作って返す**
* ``&str``：入力の **部分文字列** （参照して返す）

.. code-block:: rust

    pub fn extract_json(markdown: &str) -> Option<&str> { }

    pub fn to_snake_case(camel_case_str: &str) -> String { }

.. https://nikkie-ftnext.hatenablog.com/entry/which-choose-string-slice-or-string-in-rust-function-signature

.. revealjs-break::
    :notitle:

.. raw:: html

    <blockquote class="twitter-tweet" data-lang="ja" data-align="center" data-dnt="true"><p lang="ja" dir="ltr">Rustの文字列型多すぎ問題はミームになっている😇
    #Rust何もわからない https://t.co/kHY4rYqlYG</p>&mdash; yuki (@helloyuki_) <a href="https://x.com/helloyuki_/status/2110313741497831543?ref_src=twsrc%5Etfw">October 14, 2026</a></blockquote>
    <script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

🅱️ ``?`` 演算子
============================================================

* ``Option`` （や ``Result``）型と一緒に使う

.. code-block:: rust

    pub fn extract_json(markdown: &str) -> Option<&str> {
        let re = Regex::new(r"(?s)```json\s*(.*?)\s*```").unwrap();
        let captures = re.captures(markdown)?;
        Some(captures.get(1)?.as_str())
    }

.. _?演算子が使用できる場所: https://doc.rust-jp.rs/book-ja/ch09-02-recoverable-errors-with-result.html#%E6%BC%94%E7%AE%97%E5%AD%90%E3%81%8C%E4%BD%BF%E7%94%A8%E3%81%A7%E3%81%8D%E3%82%8B%E5%A0%B4%E6%89%80

ハテナがつかえる場所（`?演算子が使用できる場所`_）
------------------------------------------------------------

    ``Option`` を返す関数の中でのみ、``Option`` に ``?`` を使用することができます。

.. https://www.youtube.com/watch?v=9c644f1v3oo

**早期リターン** ！
------------------------------------------------------------

    もしその値が ``None`` ならば、その時点で ``None`` が関数から早期リターンされます。もしその値が ``Some`` ならば、 ``Some`` の内側の値がその式の結果の値となり、関数は継続します。 

.. https://nikkie-ftnext.hatenablog.com/entry/rust-result-why-question-operator-cause-e0277-error

3️⃣コーディングエージェントの使い方
============================================================

* エミリーさん「大和撫子になりたい」
* 私「Rustが書けるようになりたい」

**研鑽** に全振り
------------------------------------------------------------

* コーディングエージェントがRustに書き換えては、今回のプロデュースの意味がない
* コーディングエージェントは学習のサポートに使いました

お願いしたこと
------------------------------------------------------------

* 公式ドキュメントを元に、Rust置き換えの **教材** 作成
* ピンポイントで写経し、面倒な実装は依頼（環境ごとのビルド）

まとめ🌯アイマスの担当アイドルの主演公演を機に、自作PythonパッケージをRustで書き直している話
====================================================================================================

* 技術的なトピックに趣味を絡めて接点を作り楽しんでいる

技術的なツイン主演公演
------------------------------------------------------------

* emi-re × maturin
* Rust core化を適用
* Rustの学び：文字列の型、 ``?`` 演算子

聞きに来てくれてありがとう
------------------------------------------------------------

* TechTAMA、満喫してください！
* ミリオンライブ！もよろしくお願いします

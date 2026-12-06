================================================================================
ChatGPT、4歳おめでとう
================================================================================

:Event: Codex Community Meetup: Tokyo (Celebrating 4 years since the launch of ChatGPT)
:Presented: 2026/12/7 nikkie

こんにちは！「にっきー」といいます
============================================================

* `Codex Ambassador (Tokyo) <https://nikkie-ftnext.hatenablog.com/entry/announcement-one-of-codex-ambassadors-tokyo>`__
* 機械学習エンジニア・Pythonをよく書きます

.. image:: ../_static/uzabase-white-logo.png

うちのdot紹介
---------------------------------------------------

.. raw:: html

    <blockquote class="twitter-tweet" data-lang="ja" data-align="center" data-dnt="true"><p lang="ja" dir="ltr">dotを担当アイドルの見た目にしている私からすると、
    ウィジェットにできるの、最高です！！！！
    （hatch-petしていたらdotにもできたんですよ） https://t.co/sVhD74bwHB</p>&mdash; nikkie(にっきー) / にっP (@ftnext) <a href="https://x.com/ftnext/status/2111274313206878391?ref_src=twsrc%5Etfw">October 17, 2026</a></blockquote>

私の使い方
---------------------------------------------------

.. raw:: html

    <iframe width="800" height="480" src="https://ftnext.github.io/2026-slides/aidd-personal-ai-lt/my-dear-dot.html#/6"
        title="私にはOpenAIのdotsがいいみたい 〜技術的な興味深掘りの相棒として〜"></iframe>

ChatGPT歴史ふりかえり
============================================================

* 2026/12（dotsなどなど）に至るまで
* OpenAI **公式発表** を振り返りましょう
* **私の視点** で関連付けたり、流れを構成したりしています

.. _ChatGPT が登場: https://openai.com/ja-JP/index/chatgpt/

2022/11/30 `ChatGPT が登場`_
================================================================================

.. raw:: html

    <blockquote class="twitter-tweet" data-lang="ja" data-align="center" data-dnt="true"><p lang="en" dir="ltr">today we launched ChatGPT. try talking with it here: 

    https://t.co/uWra8LKFMN</p>&mdash; Sam Altman (@sama) <a href="https://x.com/sama/status/1598038815599661056?ref_src=twsrc%5Etfw">November 30, 2022</a></blockquote>
    <script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

無視できないと感じた（2023年初頭）
------------------------------------------------------------

* チャットで日英翻訳
* 「慣れないJavaのこれ、慣れてるPythonだと？」
* APIをチャットボットに組み込む

.. 動画や資料でChatGPTのヤバさを遅ればせながら認識！ワクワクもんだぁ！ https://nikkie-ftnext.hatenablog.com/entry/awaken-chatgpt-is-awesome

ヤバい、ヤバいよ、これ！
------------------------------------------------------------

.. raw:: html

    <iframe width="800" height="480" src="https://ftnext.github.io/2023-slides/stapy-march/chatgpt-is-exciting.html"
        title="ChatGPT、どれくらいヤバいかって言うとマジヤバい！"></iframe>

Chat Completions API
================================================================================

* 当時の呼称は `ChatGPT API <https://openai.com/ja-JP/index/introducing-chatgpt-and-whisper-apis/>`__
* `POST /v1/chat/completions`

.. code-block:: json

    {
      "model": "gpt-3.5-turbo",
      "messages": [{"role": "user", "content": "What is the OpenAI mission?"}] 
    }

.. https://openai.com/ja-JP/index/gpt-4-api-general-availability/

.. _simonw/llm: https://github.com/simonw/llm

`simonw/llm`_
------------------------------------------------------------

* コマンドラインからChatGPTはじめLLMにプロンプトを送れるCLIツール（2023/04 に `0.1 <https://github.com/simonw/llm/releases/tag/0.1>`__）
* Chat Completions APIの形式がデファクトになり、色んなモデルが使えて重宝（ローカルLLM）

.. code-block:: console

    llm "Prompt goes here"

🌟Function calling (2023/06)
================================================================================

.. raw:: html

    <blockquote class="twitter-tweet" data-lang="ja" data-align="center" data-dnt="true"><p lang="en" dir="ltr">GPT-4 and GPT-3.5 Turbo models in the API now support calling your custom functions, allowing the model to use tools you design for it. Also — reduced pricing &amp;amp; new model versions (including 16k context for 3.5 Turbo): https://t.co/dalfgEQ9k2</p>&mdash; OpenAI (@OpenAI) <a href="https://x.com/OpenAI/status/1668668732347129856?ref_src=twsrc%5Etfw">June 13, 2023</a></blockquote>

.. https://nikkie-ftnext.hatenablog.com/entry/getting-started-openai-gpt-function-calling

ChatGPTに関数も見せておく
------------------------------------------------------------

.. code-block:: python

    functions = [
        {
            "name": "get_current_weather",
            "description": "与えられた場所の現在の天気を取得する",
            "parameters": {
                "type": "object",
                "properties": {
                    "location": {
                        "type": "string",
                        "description": "市と州。例: San Francisco, CA",
                    },
                    "unit": {
                        "type": "string",
                        "enum": ["celsius", "fahrenheit"],
                        "description": "渡さない場合、fahrenheitの指定となる",
                    },
                },
                "required": ["location"],
            },
        }
    ]

ChatGPTが **外部の世界** に働きかけられる！
------------------------------------------------------------

.. image:: ../_static/codex-community-meetup-tokyo/function-calling.png
    :width: 80%

`Function calling and other API updates <https://openai.com/index/function-calling-and-other-api-updates/>`__

DevDay 2023にて **Parallel** function calling
------------------------------------------------------------

.. raw:: html

    <iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/U9mJuUkhUzk?si=eHNi512TVZp5EpI8&amp;start=414" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

.. https://nikkie-ftnext.hatenablog.com/entry/getting-started-openai-gpt-parallel-function-calling

.. TODO MCPに言及 tool use
    （現在のエージェントを支える技術）
    ツールをまとめるコード書くやつ

.. GPT-4o https://nikkie-ftnext.hatenablog.com/entry/openai-spring-update-2024-audio-support-gpt4o-and-desktop-app
    https://openai.com/ja-JP/index/hello-gpt-4o/

🌟reasoning model (2024/09)
================================================================================

* `OpenAI o1‑preview が登場 <https://openai.com/ja-JP/index/introducing-openai-o1-preview/>`__

    回答を生成する前により多くの時間をかけて思考するように設計されたAIモデルの新シリーズ

reasoning model
------------------------------------------------------------

* 「ステップバイステップで考えて」（zero-shot chain-of-thought）不要に
* *test time scaling*

.. _deep research のご紹介: https://openai.com/ja-JP/index/introducing-deep-research/

`deep research のご紹介`_ (2025/02)
------------------------------------------------------------

    推論を使用して大量のオンライン情報を統合し、複数ステップのタスクを完了するエージェント

* 発表時はo3モデルがベース
* 他社からも乱立したが、調査能力に **圧倒的な信頼感** があった

.. https://nikkie-ftnext.hatenablog.com/entry/chatgpt-deep-research-first-month-200-dollar-retrospective

Responses API (2025/03)
================================================================================

`エージェント構築のための新しいツール <https://openai.com/ja-JP/index/new-tools-for-building-agents/>`__

    1回の Responses API 呼び出しで、開発者は複数のツールとモデルターンを使用して、ますます複雑なタスクを解決できるようになります。

.. _クイックスタート: https://developers.openai.com/ja-JP/api/docs/quickstart?language=python

`クイックスタート`_ より（2026/12時点のコード）
------------------------------------------------------------

.. code-block:: python

    from openai import OpenAI

    client = OpenAI()

    response = client.responses.create(
        model="gpt-6.2-astra",
        tools=[{"type": "web_search"}],
        input="What was a positive news story from today?",
    )

    print(response.output_text)

Codex CLI (2025/04)
------------------------------------------------------------

* https://github.com/openai/codex
* `OpenAI o3 と o4-mini が登場 <https://openai.com/ja-JP/index/introducing-o3-and-o4-mini/>`__ にて発表
* オープンソースのハーネス実装例・Responses API利用例としても見ています

まるで **シェル芸人** (2025/11の登壇)
------------------------------------------------------------

.. raw:: html

    <iframe width="800" height="480" src="https://ftnext.github.io/2025-slides/lunchwithai-codex2/invincible-code-reading.html#/3/5"
        title="Codex CLIで加速するコードリーディング"></iframe>

GPTモデルは信頼できるコードを書く（＝ *失職*）
------------------------------------------------------------

* チャット時代も書けてはいた（補完）
* 実際の **コードベースを操作** （function calling）
* 思考してバグやエラーを **修正** する（reasoning model）

.. Codex App (2026/02) https://openai.com/ja-JP/index/introducing-the-codex-app/

.. _GPT‑5.4 が登場: https://openai.com/ja-JP/index/introducing-gpt-5-4/

`GPT‑5.4 が登場`_ (2026/03)
================================================================================

* 「ネイティブで最先端の **コンピュータ操作能力** を備えた、当社初の汎用モデル」
* コーディング能力 + コンピュータ操作能力により `（ほぼ）あらゆる作業に対応する Codex <https://openai.com/ja-JP/index/codex-for-almost-everything/>`__ (2026/04)
* 無茶めな作業を任せても、遂行して応えてくれる経験多数

.. コンピュータ操作能力はカット
    https://openai.com/ja-JP/index/computer-using-agent/

ChatGPT Work (2026/07)
------------------------------------------------------------

* UIがChatと **Work** に（`ChatGPT は、あなたの最も意欲的な取り組みのパートナーに <https://openai.com/ja-JP/index/chatgpt-for-your-most-ambitious-work/>`__）
* WorkにGitHubのURLを渡すと、クローンしてソースコードに基づいて回答してくれて便利です

Agents API (2026/09)
------------------------------------------------------------

* 「アプリケーションから Codex ハーネスを利用できます」（docs `Agents API <https://developers.openai.com/ja-JP/api/docs/guides/agents-api/overview>`__）
* 「1 回の API 呼び出しでクラウドエージェントを構築」（`Agents API のご紹介 <https://openai.com/ja-JP/index/introducing-the-agents-api/>`__）
* Workやdots、作れるのでは...？

.. https://x.com/ftnext/status/2108148723180298565

まとめ：GPTモデルの進化🌟
================================================================================

* function calling
* reasoning model
* GPT-5.4：コーディング能力 + コンピュータ操作能力

よりよいツールを提供するOpenAI
------------------------------------------------------------

* モデルの進化（前スライド）
* API：Responses / Agents
* IMO dotsやChatGPT pluginsは便利な機能と同時に *サンプル作例* でもあるのでは（可能性を示している）

.. https://nikkie-ftnext.hatenablog.com/entry/openai-devday-2023-agent-sooooooo-hot
.. https://nikkie-ftnext.hatenablog.com/entry/openai-devday-2025-keynote-you-just-need-an-idea-era

ChatGPT、4歳おめでとう
================================================================================

*You just need [an idea]* (DevDay 2025)

Thank you for listening

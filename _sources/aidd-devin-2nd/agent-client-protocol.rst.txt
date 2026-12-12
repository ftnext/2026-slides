:ogp_title: Agent Client Protocol 〜お気にのコーディングエージェントを連れて〜
:ogp_event_name: aidd-devin-2nd
:ogp_slide_name: agent-client-protocol
:ogp_description: Devin 2nd Anniversary Meetup Japan
:ogp_image_name: aidd-devin-2nd

================================================================================
お気にのコーディングエージェントを連れて
================================================================================

お気にのコーディングエージェントを連れて
================================================================================

Agent Client Protocol

:Event: Devin 2nd Anniversary Meetup Japan
:Presented: 2026/12/9 nikkie

こんにちは！「にっきー」といいます
============================================================

* `Devin Ambassador <https://x.com/ftnext/status/2069459222040105357>`__
* 機械学習エンジニア・Pythonをよく書きます

.. image:: ../_static/uzabase-white-logo.png

.. _SWE-2.1無料: https://x.com/dabit3/status/2128892268815724934

Devin、おめでばーす！（`SWE-2.1無料`_ 最高！）
---------------------------------------------------

.. raw:: html

    <iframe width="800" height="480" src="https://ftnext.github.io/2025-slides/aidd-devin-1st/windsurf-minus-tempo.html"
        title="SWE-1.5、速さは 魔性"></iframe>

お気に入り
============================================================

* 気に入ったものを身につけたいですよね
* 略して「お気に」。用例： `お気にのワンピがないから 今日は行けない <https://youtu.be/w0FMKyTfeI0?si=KM8iRGbHG32_-m30&t=570>`__

Agent Client Protocol
---------------------------------------------------

* Zedから提案されたプロトコル（2025/08 `Bring Your Own Agent to Zed — Featuring Gemini CLI <https://zed.dev/blog/bring-your-own-agent-to-zed>`__） [#acp-inspired-lsp]_
* ✅ お気にのエージェント × お気にのエディタ

.. [#acp-inspired-lsp] LSP (`Language Server Protocol <https://microsoft.github.io/language-server-protocol/>`__) を意識

登場人物
---------------------------------------------------

:Agent: コーディングエージェント
:Client: エディタ

.. revealjs-break::
    :notitle:

.. raw:: html

    <blockquote class="twitter-tweet" data-lang="ja" data-align="center" data-dnt="true"><p lang="en" dir="ltr">Cursor is now available as an agent inside JetBrains IDEs through the Agent Client Protocol. 

    Install it via the ACP Registry from the agent selector. No JetBrains AI subscription required. 

    Big thanks to @cursor_ai for building the ACP ecosystem with us! Learn more: https://t.co/652OEw7W0U</p>&mdash; JetBrains (@jetbrains) <a href="https://x.com/jetbrains/status/2029224877203337277?ref_src=twsrc%5Etfw">March 4, 2026</a></blockquote>
    <script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

DevinのACP事例を2つ紹介
================================================================================

1. Agentとして
2. Client（エディタ）として

**可能性** を感じていただければ！ [#awesome-devin-acp-support]_

.. [#awesome-devin-acp-support] 春のMergeでACPサポートを見てめちゃめちゃテンション上がりました。世に出て嬉しいですし広めたいです

1️⃣ Devin CLI
================================================================================

    ターミナルでローカルのコーディングエージェントを起動し、作業を Devin Cloud に引き継ぎ（`Devin CLI の紹介 <https://docs.devin.ai/ja/cli/introducing-devin-cli>`__）

.. revealjs-break::
    :notitle:

.. raw:: html

    <blockquote class="twitter-tweet" data-lang="ja" data-align="center" data-dnt="true"><p lang="en" dir="ltr">The terminal hasn’t changed much since the 1970s. What you do with it has.  

    Introducing Devin for Terminal: everything we learned building Devin, now as a local agent, available right in your shell.

    And when your work outgrows your laptop, hand it off to the cloud.</p>&mdash; Cognition (@cognition) <a href="https://x.com/cognition/status/2048821234281181302?ref_src=twsrc%5Etfw">April 27, 2026</a></blockquote>

.. revealjs-break::
    :notitle:

.. raw:: html

    <blockquote class="twitter-tweet" data-lang="ja" data-align="center" data-dnt="true"><p lang="en" dir="ltr">Introducing Devin Cloud in Terminal and devin ssh: two new ways to use Devin's computer.

    Create, steer, and resume Devin Cloud sessions right in your CLI with /cloud.

    And for the first time, SSH into Devin's dedicated VM, then /handoff the work back to your own device.</p>&mdash; Cognition (@cognition) <a href="https://x.com/cognition/status/2102104259219406886?ref_src=twsrc%5Etfw">September 21, 2026</a></blockquote>

.. _devin acp: https://docs.devin.ai/ja/cli/reference/commands#devin-acp

`devin acp`_ （ACPのAgent）
---------------------------------------------------

    Devin を、stdio 経由で Agent Client Protocol (ACP) サーバーとして実行します。

    このサブコマンドは、ACP 対応のエディタや IDE (Windsurf や Zed など) からサブプロセスとして呼び出されることを想定しています。

ACPエディタの例：Zed
---------------------------------------------------

* *The world's fastest IDE. Open source.*
* https://zed.dev/
* AtomやTree-sitterの開発元

例：ZedにDevin CLIをACP接続
---------------------------------------------------

.. figure:: ../_static/aidd-devin-2nd/zed-acp-registry.png

    :guilabel:`zed: acp registry` （`External Agentsのドキュメント <https://zed.dev/docs/ai/external-agents#registry>`__） [#zed-acp-devin]_

.. [#zed-acp-devin] https://zed.dev/acp/agent/devin

.. revealjs-break::

.. image:: ../_static/aidd-devin-2nd/devin-cli-in-zed.png

🌯1️⃣ Devin CLI（ACPのAgentとして）
================================================================================

* Zedを例にしましたが、お気にのエディタがACP対応であれば繋いでみてください！
* Devin CLIとの接続を待つ `クライアントたち <https://agentclientprotocol.com/get-started/clients>`__

2️⃣ Devin Desktop
================================================================================

    自分のマシンで Devin を実行したり、クラウドにタスクを委任したり、Agent Client Protocol (ACP) 経由でサードパーティのエージェントを接続したりできます。（`Devin Desktop のご紹介 <https://docs.devin.ai/ja/desktop/introducing-devin-desktop>`__）

.. revealjs-break::
    :notitle:

.. raw:: html

    <blockquote class="twitter-tweet" data-lang="ja" data-align="center" data-dnt="true"><p lang="en" dir="ltr">Introducing Devin Desktop.

    Manage fleets of local and cloud agents from one surface. Plan, delegate, review, and ship without leaving your editor.</p>&mdash; Cognition (@cognition) <a href="https://x.com/cognition/status/2061889596703551926?ref_src=twsrc%5Etfw">June 2, 2026</a></blockquote>

.. revealjs-break::
    :notitle:

.. raw:: html

    <blockquote class="twitter-tweet" data-lang="ja" data-align="center" data-dnt="true"><p lang="en" dir="ltr">Today we're introducing a refreshed Devin Desktop app, with an agent command center designed to be smoother and more polished than ever before. https://t.co/4SAMxsKOwG</p>&mdash; Cognition (@cognition) <a href="https://x.com/cognition/status/2113671026286682500?ref_src=twsrc%5Etfw">October 23, 2026</a></blockquote>

.. revealjs-break::
    :notitle:

.. raw:: html

    <blockquote class="twitter-tweet" data-lang="ja" data-align="center" data-dnt="true"><p lang="en" dir="ltr">Devin Desktop supports the Agent Client Protocol (ACP), and is now compatible with Codex, Claude Agent, OpenCode, and any other ACP-compatible agent.

    This lets users manage multiple agents from one surface and share context between them. https://t.co/8Obq6CCYFM</p>&mdash; Devin Developers (@devindevelopers) <a href="https://x.com/devindevelopers/status/2061889086760145232?ref_src=twsrc%5Etfw">June 2, 2026</a></blockquote>

.. _Agent Command Center: https://docs.devin.ai/ja/desktop/agent-command-center

Agent Command Center、超便利
---------------------------------------------------

.. image:: ../_static/aidd-devin-2nd/switch-to-agents-view.png
    :alt: 「Agents view」をクリックして切り替え

Devin CLIのセッションもクラウドのセッションも **1箇所** で見られます

.. _Devin DesktopでACPの設定: https://docs.devin.ai/ja/desktop/acp#enabling-custom-agents

`Devin DesktopでACPの設定`_
---------------------------------------------------

* コマンドパレット（:kbd:`Cmd+Shift+P` または :kbd:`Ctrl+Shift+P`）
* :guilabel:`Open Devin User Settings` を選んでAgentsの欄へ

利用したいエージェントを :guilabel:`Enable`
---------------------------------------------------

* 私の環境では軒並みFailedとなった（後述）
* **SWE-2.1に解決を依頼** して3/3解決 [#nikkie-blog-devin-acp]_

.. [#nikkie-blog-devin-acp] `Devin DesktopはなんとDevin以外のコーディングエージェントも使えます！ 〜Codex、GitHub Copilot、Antigravityを例に〜 <https://nikkie-ftnext.hatenablog.com/entry/devin-desktop-as-editor-in-agent-client-protocol-connection-examples>`__

お気にのエージェントたち！
---------------------------------------------------

.. image:: ../_static/aidd-devin-2nd/desktop-acp-example.png

例：Codex CLIのACP接続 [#zed-acp-codex-cli]_
---------------------------------------------------

* Devin Desktopは `@agentclientprotocol/codex-acp <https://www.npmjs.com/package/@agentclientprotocol/codex-acp>`__ （アダプタ）を使っている
* 私の環境は :file:`~/.npmrc` で ``min-release-age`` を指定していたため、Devin Desktop (3.16.16)が要求する2.13.0がインストールできなかった

.. [#zed-acp-codex-cli] https://zed.dev/acp/agent/codex-cli

ACP接続時の設定
---------------------------------------------------

.. code-block:: json
    :caption: :file:`~/Library/Application Support/Devin/User/settings.json`

    "devin.acp.agentEnv": {
      "codex-acp": {
        "npm_config_min_release_age": "2"
      }
    }

⚠️Sign in with ChatGPTはACPとは別機能です
---------------------------------------------------

* ChatGPTのサブスクで使っているCodex CLIをACPでDevin Desktopに持ち込んだ
* それとは別に、ChatGPTのサブスクをDevinに持ち込んでGPTモデルを使う（`Sign in with ChatGPT <https://devin.ai/blog/sign-in-with-chatgpt>`__）もあります

ACP Registry
---------------------------------------------------

* https://agentclientprotocol.com/get-started/registry
* お気にのコーディングエージェントのサポート状況を確認し、Devin Desktop（やお気にのエディタ）でお試しください！

🌯2️⃣ Devin Desktop（ACPのClientとして）
================================================================================

* Devin DesktopはACP対応エディタ
* お気にのコーディングエージェント [#acp-agents]_ がACPサポートしていたら、Devin Desktopからも使えます！

.. [#acp-agents] https://agentclientprotocol.com/get-started/agents

🌯お気にのコーディングエージェントを連れて
================================================================================

* Devin CLIは、 **A** CPのAgent
* Devin Desktopは、A **C** PのClient
* Agent Client Protocolの可能性、少しでも感じていただけましたか？

さらに **自作** もできます
---------------------------------------------------

* PythonはじめとしたACPの **SDK** [#nikkie-blog-acp-sdk-quickstart]_
* https://github.com/agentclientprotocol/python-sdk
* 夢想：GPT-6.2 & SWE-2.1のOrchestrator（SDKで組めたり？）

.. [#nikkie-blog-acp-sdk-quickstart] `Agent Client Protocol 素振りの記：Quickstart に沿って、Python で実装した Agent と Client を動かす <https://nikkie-ftnext.hatenablog.com/entry/agent-client-protocol-python-sdk-quickstart-echo-agent-and-zed-python-clients>`__

.. Devin Desktopに集めたが、ChatGPT Appから呼び出している自分（慣れとは怖いものですね）

ご清聴ありがとうございました！
--------------------------------------------------

`Devin Bots <https://nikkie-ftnext.hatenablog.com/entry/devin-bots-first-impression-awesome-speech-recognition-comaintainer>`__ ・ `Devin Apps <https://nikkie-ftnext.hatenablog.com/entry/devin-apps-from-static-page-to-web-app-limited-sharing>`__ などなど、Devinは大変熱いです！

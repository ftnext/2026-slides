
================================================================================
お気にのコーディングエージェントを連れて
================================================================================

お気にのコーディングエージェントを連れて
================================================================================

Agent Client Protocol

:Event: Devin 2nd Anniversary Meetup Japan
:Presented: 2026/12/9 nikkie

.. TODO Devin DesktopやDevin CLIの2026年の大きなアップデート伝えたい

こんにちは！「にっきー」といいます
============================================================

* `Devin Ambassador <https://x.com/ftnext/status/2069459222040105357>`__
* 機械学習エンジニア・Pythonをよく書きます

.. image:: ../_static/uzabase-white-logo.png

Devin、おめでばーす！（SWE-2.1無料最高！）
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

* Zedから提案されたプロトコル（2025/08 `Bring Your Own Agent to Zed — Featuring Gemini CLI <https://zed.dev/blog/bring-your-own-agent-to-zed>`__）
* ✅ お気にのエージェント × お気にのエディタ

.. LSP (Language Server Protocol)

登場人物
---------------------------------------------------

:Agent: コーディングエージェント
:Client: エディタ

.. 事例（IntelliJ、Cursor）

DevinのACP事例を2つ紹介
================================================================================

1. Agentとして
2. Client（エディタ）として

**可能性** を感じていただければ！

1️⃣ Devin CLI（ACPのAgentとして）
================================================================================

    ターミナルでローカルのコーディングエージェントを起動し、作業を Devin Cloud に引き継ぎ（`Devin CLI の紹介 <https://docs.devin.ai/ja/cli/introducing-devin-cli>`__）

.. _devin acp: https://docs.devin.ai/ja/cli/reference/commands#devin-acp

`devin acp`_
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

    :guilabel:`zed: acp registry` （`External Agentsのドキュメント <https://zed.dev/docs/ai/external-agents#registry>`__）

.. https://zed.dev/acp/agent/devin

.. revealjs-break::

.. image:: ../_static/aidd-devin-2nd/devin-cli-in-zed.png

🌯1️⃣ Devin CLI（ACPのAgentとして）
================================================================================

* Zedを例にしましたが、お気にのエディタがACP対応であれば繋いでみてください！
* Devin CLIとの接続を待つ `クライアントたち <https://agentclientprotocol.com/get-started/clients>`__

2️⃣ Devin Desktop（ACPのClientとして）
================================================================================

    自分のマシンで Devin を実行したり、クラウドにタスクを委任したり、Agent Client Protocol (ACP) 経由でサードパーティのエージェントを接続したりできます。（`Devin Desktop のご紹介 <https://docs.devin.ai/ja/desktop/introducing-devin-desktop>`__）

.. WindsurfがDevin Desktopになったはず（2026年内に）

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
* **SWE-2.1に解決を依頼** して3/3解決

.. https://nikkie-ftnext.hatenablog.com/entry/devin-desktop-as-editor-in-agent-client-protocol-connection-examples

お気にのエージェントたち！
---------------------------------------------------

.. image:: ../_static/aidd-devin-2nd/desktop-acp-example.png

.. （春のMergeでACPサポートを見て感動した）

例：Codex CLIのACP接続
---------------------------------------------------

* Devin Desktopは `@agentclientprotocol/codex-acp <https://www.npmjs.com/package/@agentclientprotocol/codex-acp>`__ （アダプタ）を使っている
* 私の環境は :file:`~/.npmrc` で ``min-release-age`` を指定していたため、Devin Desktop (3.16.16)が要求する2.13.0がインストールできなかった

.. https://zed.dev/acp/agent/codex-cli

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
* お気にのコーディングエージェントがACPサポートしていたら、Devin Desktopからも使えます！

.. https://agentclientprotocol.com/get-started/agents

🌯お気にのコーディングエージェントを連れて
================================================================================

* Devin CLIは、 **A** CPのAgent
* Devin Desktopは、A **C** PのClient
* Agent Client Protocolの可能性、少しでも感じていただけましたか？

さらに **自作** もできます
---------------------------------------------------

* PythonはじめとしたACPの **SDK**
* Devin Desktopに集めたが、ChatGPT Appから呼び出している自分（慣れとは怖いものですね）
* 夢想：GPT-6.2 & SWE-2.1のOrchestrator（SDKで組めたり？）

ご清聴ありがとうございました！
--------------------------------------------------

Devin Bots・Devin Appsなどなど、Devinは大変熱いです！

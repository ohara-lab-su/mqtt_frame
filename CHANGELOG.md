# Changelog

## v0.1.5 (2026-12-31)

- Because numerous critical bugs were found in the changes made over the preceding
  24 hours, this release reverts
  the changes remaining from v0.1.3 and v0.1.4. Topic validation,
  group subscriptions and response routing now use the v0.1.2 implementation.
  [v0.1.4](https://github.com/ohara-lab-su/mqtt_frame/pull/15) restored only the client ID selection
  changed in [v0.1.3](https://github.com/ohara-lab-su/mqtt_frame/pull/14). [v0.1.5](https://github.com/ohara-lab-su/mqtt_frame/pull/16)
  reverted the remaining changes. Both earlier tags remain in place.
  Compared with `main` just before v0.1.3, v0.1.5 differs only in the
  version in `pyproject.toml` and this changelog.
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.1.4 (2026-12-31)

- Restore the v0.1.2 expression for selecting the default server client ID.
  A supplied ID is used directly. An empty ID defaults to `server-<name>`.
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.1.3 (2026-12-31)

- Use explicit branching and iteration for MQTT topic validation, group
  subscriptions, and reading response destinations. The topic comparison
  covered 39 cases against v0.1.2.
  The server also switched to an explicit check for an empty client ID before
  creating the connection. v0.1.4 reverted that change.
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.1.2 (2026-12-24)

- bugfix
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.1.1 (2026-12-22)

- Exposed the installed distribution version through the package
  `__version__` and `version.py`'s `version()`. Manage the version in
  pyproject.toml.
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

## 0.1.0 (experimental)

- Pythonデバイスクラスの動的RPC公開とクライアントProxyを試作。
- MQTT 5 Response Topic / Correlation Dataによる単一対象RPCを実装。
- RPCと独立したPublisher / Subscriberを追加。
- 英語・日本語Sphinxドキュメント、GitHub Pages、PyPI公開ワークフローを追加。
- 一対多応答集約、property透過化、実Broker試験は当初未完了。

- aMQTT Brokerを通常依存関係に追加し、`mqtt-frame-broker` 起動コマンドを提供。
- MQTT 3.1.1 に通信プロトコルを統一し、返信先を本文で管理。

- examples/README.md をBrokerのPythonスクリプト起動から一対一・一対多の実行順序まで日英で改訂。docs/ja・docs/en の使用方法にも反映。

- MQTT Brokerを使用した最低限の動作テストを実施。テストフェーズとしてREADMEとドキュメントの検証状況を更新（再送・切断・多数接続・異常系は未検証）。

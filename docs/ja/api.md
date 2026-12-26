# API

## 機器の操作と応答

`DeviceServer` に登録した機器の公開メソッドを、同じ機器名の
`DeviceClient` から呼び出します。`DeviceProxy` は `DeviceClient` の別名です。
機器側の例外は `RemoteError` として届きます。応答が期限内に届かなければ
`TimeoutError` になります。タイムアウトだけでは操作の成否を判定できません。

```{eval-rst}
.. autoclass:: mqtt_frame.DeviceServer
   :members:
   :undoc-members:
```

```{eval-rst}
.. autoclass:: mqtt_frame.DeviceClient
   :members:
   :undoc-members:
```

```{eval-rst}
.. autoexception:: mqtt_frame.RemoteError
```

## トピックへの配信

`Publisher.publish()` で送った値を `Subscriber.subscribe()` で登録した
コールバックで受け取ります。複数機器に同じ操作を送る場合は
`GroupPublisher.call()` を使います。各機器の戻り値は集約されません。

```{eval-rst}
.. autoclass:: mqtt_frame.Publisher
   :members:
   :undoc-members:
```

```{eval-rst}
.. autoclass:: mqtt_frame.Subscriber
   :members:
   :undoc-members:
```

```{eval-rst}
.. autoclass:: mqtt_frame.GroupPublisher
   :members:
   :undoc-members:
```

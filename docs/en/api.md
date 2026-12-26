# API

## Device requests and replies

Call a public method of the device registered with `DeviceServer` through
a `DeviceClient` with the same device name. `DeviceProxy` is an alias of
`DeviceClient`. A remote exception raises `RemoteError`. If no reply
arrives before the deadline, `TimeoutError` leaves the outcome unknown.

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

## Publishing to topics

The callback registered with `Subscriber.subscribe()` receives values
sent by `Publisher.publish()`. To send one operation to a group of
devices, use `GroupPublisher.call()`. It does not collect their replies.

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

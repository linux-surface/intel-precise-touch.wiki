Events describe messages that are either sent to the ME or received by it.
They are represented as an unsigned 32-bit integer.

Depending on the event, the message will additionally contain more data,
depending on whether the message is a [[command|Commands]] or a
[[response||Responses]].

The following IPTS events are currently known:

* [[GET_DEVICE_INFO]]
* [[SET_MODE]]
* [[SET_MEM_WINDOW]]
* [[QUIESCE_IO]]
* [[READY_FOR_DATA]]
* [[FEEDBACK]]
* [[CLEAR_MEM_WINDOW]]
* [[NOTIFY_DEV_READY]]
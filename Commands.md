Commands are events [1] that get sent from the host to the ME,
requesting an action or a response from it. They will consist of the 4 byte
command code, and 320 bytes of data that is sent, describing the payload of
the command.

```C
struct ipts_command {
    u32 code;
    u8 data[320];
};
```

If the full 320 bytes are not used for the payload, they should be filled with
zeroes instead.

-----
* [1] [Events](Events)
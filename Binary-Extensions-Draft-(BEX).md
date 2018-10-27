
BEX is a format designed to add additional functionality to Cryptodog.

Rather than replacing and/or modifying Multiparty and OTR, it uses them as a vehicle for the transmission of BEX metadata.

** This draft has not yet been finalized. Feel free to offer suggestions, concerns and comments to improve it. **

## Format

```
[ 0-3 ] magic bytes
[ 4-? ] Submessage count (varint)
 [ ? + 0 ] Submessage header (varint)
 [ ? + ? ] Submessage data (length of header type)
```

BEX makes use of non-UTF8 messages (which are not supported and currently crash Cryptodog clients) with a binary format.

In this context, "varint" refers to a LEB-128 unsigned integer field.

This functionality can be provided by [etc](https://github.com/superp00t/etc-js).

Each BEX message is prefixed with the magic bytes `0xBB, 0x0E, 0xFF` to separate it from a UTF-8 Cryptodog message.

Then, a message contains a header describing how many sub-messages it contains.

What follows is the sub-messages. Each submessage contains a header varint.

The value of this header determines the content of the submessage type.

## Submessage Types

- 0: unknown / failure

Users should not ever send a unknown header, as it is a reserved value for handling non-BEX messages.

This message has no body.

- 1: change color

This is a message a user sends when they want to change their display color.

This message's body is 3 bytes which are converted into a 6-character hexadecimal string, which is an HTML color code. For instance, a body `0xAA, 0xBB, 0xCC` means the HTML color #AABBCC.

- 2: composing notification

This is a message a user sends when they want to notify a peer that they are currently composing a text message.

This message has no body.

- 4: paused notification

This is a message a user sends when they want to notify a peer that they have stopped typing.

This message has no body.

- 5: file attachment

This message is sent when a user has uploaded a file ciphertext successfully to a BEX Attachment Server. (Refer to [File Attachments](#file-attachments) to learn how to use this)

This message's body is as follows:
```
[0 - 32]  Encryption key
[32 - 56] Encryption nonce
[56 - ?]  File MIME type (varint-prefixed string)
[?  - ? + 16] File UUID      (16 bytes)
```  

- 6: text message

This message provides a special method for sending typed UTF-8 strings through BEX.
```
[0 - ?] Text type  (varint-prefixed string) (e.g. json, html, markdown)
[? - ?] Text value (varint-prefixed string 
```

- 7: i am a bot

This message should be sent by bots to signify that they are bots, so users that do not like viewing automated messages can opt out of conversing with them.

This message has no body.

# File Attachments
# BEX 

BEX is a new format designed to add additional functionality to Cryptodog and software which uses Cryptodog's messaging protocols.

Rather than replacing and/or modifying Multiparty and OTR, it uses them as a vehicle for the transmission of metadata which extends the functionality of Cryptodog.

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

- 2: 
 

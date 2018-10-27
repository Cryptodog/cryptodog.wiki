# BEX 

BEX is a new format designed to add additional functionality to Cryptodog and software which uses Cryptodog's messaging protocols.

Rather than replacing and/or modifying Multiparty and OTR, it uses them as a vehicle for the transmission of metadata which extends the functionality of Cryptodog.

## Format

BEX makes use non-UTF8 messages (which are not supported and currently crash Cryptodog clients) with a binary format.

In this context, "varint" refers to a LEB-128 unsigned integer field. (This functionality is added by [etc](https://github.com/superp00t/etc-js) )

Each BEX message is prefixed with the magic numbers 0xBB, 0x0E, 0xFF.

Then, a message contains a header describing how many sub-messages it contains.

What follows is the sub-messages. Each submessage contains a header varint.

The value of this header determines the content data of the 
 

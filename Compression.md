When I first started working on fldsmdfr, it wasn't really built to be a full protocol solution. Originally, it began as a JSON compression algorithm that would convert JSON objects into minimal byte buffers.

The thing is, JSON is an awesome data format - quite possibly the best data format around currently. It's very simple, dynamic, and incredibly human readable. Except... applications don't typically need dynamic and human readable for network communication. It's great for config files but not really for sending data over a wire.

So here's how the fldsmdfr compression algorithm solves this issue: we trade out the dynamic features and human readability for a smaller byte size. The way this works is we declare a **static map** which is a JSON object that describes the data types for future compression. You can then use the static map to compress a JSON object into its minimal binary representation.

### Built-in Types

 - **string**: UTF-8 encoded strings (there's only one byte which you must not use: EOT or 0x02) - stored as byte array representation of the string ending with an EOT byte (size of `n+1` for strings of length `n`).
 - **boolean**: true or false - stored as a 0x00 for false and 0x01 for true (size of `1`).

#### Types from node.js buffer module

*Note: `BE` is `big-endian` and `LE` is `little-endian`.*

 - **Int8**: signed 8-bit integer (range: -128 to 127).
 - **UInt8**: unsigned 8-bit integer (range: 0 to 255).
 - **Int16BE/LE**: signed 16-bit integer (range: -32768 to 32767).
 - **UInt16BE/LE**: unsigned 16-bit integer (range: 0 to 65536).
 - **Int32BE/LE**: signed 32-bit integer (range: -2147483648 to 2147483647).
 - **UInt32BE/LE**: unsigned 32-bit integer (range: 0 to 4294967296).
 - **DoubleBE/LE**: 64-bit double value (range: -18446744073709552000 to 18446744073709552000).

#### Complex Types

 - **RegExp**: casted to string, compressed/decompressed as string.
 - **Date**: compressed/decompressed as doubles in big-endian.

### Type aliases

The type module has built-in support for type aliases for convenience and readability.

The actual type names are resolved using the [`type-detect`](https://www.npmjs.com/package/type-detect) module and alias map.

Here are the default aliases:

 - `number` and `Number` are aliases for `DoubleBE`.
 - `Arguments` is an alias for `Array` - this is so that you can pass an arguments object and it will be compressed & decompressed as an array.
 - `regex` is an alias for `RegExp`.

#### Defining new aliases

To define a new alias, simply use `Types.alias('my-alias', 'actual-type')`. For example:

```javascript
var Types = require('fldsmdfr/lib/types')

Types.alias('num-le', 'DoubleLE')
```

### Creating types

To create a new type, simply add a new object to the `Types` object. The object must have a `compress`
method which compresses a value into bytes and a `decompress` method that converts bytes back into a value.

#### compress method

The compress method takes a single argument which will be the value found in the JSON object that requires compression. The return value must be a node `buffer` object with the compressed bytes.

```javascript
Types.boolean = {
   compress: value => {
     // the compressed value can just be a single byte
     let compressedValue = value ? 0x01 : 0x00

     // turn it into a buffer
     return Buffer.from([ compressedValue ])
   }

   // ...
}
```

#### decompress method

The decompress method takes a single argument: a `buffer` object. This buffer starts with the compressed bytes, but also contains all other values in the JSON object. Due to this, you must parse out the bytes that you need for decompression and return the rest of the buffer for continued decompression.

The decompress method must also return the decompressed value. You must return these two pieces of data as an array, the first element of which is the decompressed value and the second value would be the rest of the array.

Example of decompressing a boolean value:

```javascript
Types.boolean = {
  // ...

  decompress: buffer => {
    // decompress value
    let value = buffer[0] === 0x00

    // trim off the first byte, it's all we used
    buffer = buffer.slice(1)

    // return value first, then buffer
    return [ value, buffer ]
  }
}
```

### Best Practices

 - Use aliases instead of defining meta types that simply use an existing type.
 - For new types, utilize existing type compression rather than reimplementing it. For instance, the regex compression/decompression uses the string type but adds a bit of wrapping on top.
 - Use the minimum required type. For instance, if you know your number field will always be a positive number less than 65535 (i.e. a port number), you only need a 16-bit unsigned integer - so don't use `number` (which is really a 64-bit double - 4x as much memory as you need).
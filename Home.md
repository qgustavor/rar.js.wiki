Welcome to the rar.js wiki!

## Basic example:

```javascript
// Load the library (UMD loading is also supported)
import * as rar from 'qgustavor/rar.js'

// The library uses promises, so we can use async/await
async function runExample () {
  // Load the data from the RAR file (this example uses window.fetch)
  const response = await window.fetch('example.rar')
  const data = await response.arrayBuffer()

  // It accepts Node Buffers or anything which can be converted into one
  // (like strings, typed arrays or array buffers)
  const archive = await rar.loadFile({ file: data })

  // The files inside the archive are stored in archive.entries
  console.log(archive.entries[0].name) //> example.txt

  // To get the contents of a file use the getEntry function
  const entry = await rar.getEntry(archive, archive.entries[0])
  console.log(entry) //> Hello world!
}

runExample()
```

In this example, the promise resolves when the archive has been opened and validated successfully. If the archive is of an invalid format or cannot be read, an appropriate error will be thrown.

In the above example both `archive` and `archive.entries[0]` are plain objects: no classes or prototypes are being used in order to improve performance. Also, the entire file was loaded in memory: you can use streams to avoid that, for more info check [the streaming example](#streaming-example).

Split Volumes
---

When dealing with entries you have retrieved via `getEntry`, make sure you check the `partial` boolean in the entry object.

If this boolean is true, then the returned `Buffer` will be a partial file. You must request that the user open the previous or next volume and prepend/append to the `Buffer` to be able to retrieve the full file.

To find out if the file is continued in a previous or next volume, see `continues` and `continuesFrom`.

## Entry Properties

* `name` File name
* `path` File path within the archive, including file name
* `size` Size of the unpacked file
* `sizePacked` Size of the packed file
* `crc` CRC of the file (integer, not hexadecimal)
* `offset` Offset within the archive
* `blockSize` Size of this entry within the archive (including headers)
* `headerSize` Size of the header for this entry
* `encrypted` Boolean specifying if the file is password protected or not
* `version` RAR version used
* `time` JavaScript Date of the file
* `method` Compression method used, will equal one of the method constants
* `os` Operating system used (`Windows`, `MS-DOS`, `OS/2`, `Unix`, `Mac` or `BeOS`)
* `partial` Boolean specifying if the file is partial available due to split volumes. Use `continues` and `continuesFrom`.
* `continuesFrom` Boolean specifying if the file continues from a previous volume
* `continues` Boolean specifying if the file continues into the next volume

## Streaming Example

This example is targetted to Node. In browser you can use [filereader-stream](https://github.com/maxogden/filereader-stream) (but you need to convert options to make it work like `fs.createReadStream`).

Avoiding loading from sources where opening a new stream is costly, like [http](https://github.com/jhiesey/stream-http) or [webtorrent](https://github.com/feross/webtorrent), as the library load many parts of the file in order to parse the file. If possible cache the first bytes of the file, where the most reads happen.

```javascript
// Like before, load the library
const rar = require('qgustavor/rar.js')
const util = require('util')
const fs = require('fs')

// We need the total file size in order to stream, so use fs.stat
const stat = util.promisify(fs.stat)

async function runExample () {
  // Get the total file size
  const {size} = await stat('example.rar')

  // Provide a createReadStream function and the file size
  // (similar to https://github.com/jhiesey/videostream)
  const archive = await rar.loadFile({
    createReadStream: (opts) => fs.createReadStream('example.rar', opts),
    fileSize: size
  })

  // The rest is the same as the previous example
  console.log(archive.entries[0].name) //> example.txt
  const entry = await rar.getEntry(archive, archive.entries[0])
  console.log(entry) //> Hello world!
}

runExample()
```
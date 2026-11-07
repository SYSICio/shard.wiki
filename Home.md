Welcome to the shard wiki!

## 1. What is our shard?
This shard tool allows you to create file chunks in a simple, easy-to-understand, and fast way. The tool supports packing and unpacking.

## 2. How to use?
After successful installation, you can type `shard` in cmd or PowerShell (no administrator privileges required) to use the product.

## 3. What is our content?
After typing `shard` in the command line, if the installation is successful, you will see something like:

```text
shard - file chunking tool
Format: .shard = ZIP(STORE) + dual INI + fixed-size chunks

Usage:
  shard pack <files...> [options]
  shard unpack <package> [options]
  shard verify <package>
  shard info <package>
  shard list <package>
  shard help [command]
  shard version

Commands:
  pack       Split files into chunks and pack into .shard
  unpack     Unpack .shard and reassemble original files
  verify     Verify package integrity without extracting
  info       Show package metadata (files, sizes, chunk counts)
  list       List every entry inside the .shard
  help       Show this help, or help for a specific command
  version    Show version

Run `shard help pack` or `shard help unpack` for options.

Examples:
  shard pack eg.exe -s 1MB
  shard pack a.txt b.txt -s 512KB -o shards
  shard unpack eg.exe.shard -o D:\out
  shard unpack eg.exe.shard --verify-only
  shard verify eg.exe.shard
  shard info eg.exe.shard
```

## 4. Security and other features
shard uses 2-3 hash corrections to confirm whether data has been tampered with (but cannot guarantee restoration), and it has a testing feature for resumable transfers. If a file has a shard backup, errors are easier to detect with the shard backup, and the user will be notified during unpacking.
The generated SHA-256 files can be deleted directly, or you can choose not to generate them. You can change the extension of the .shard file to .zip and extract it to observe the structure.

## 5. Statement
shard is made with Python.
All copyrights belong to ©aimadeafm - SYSICio.
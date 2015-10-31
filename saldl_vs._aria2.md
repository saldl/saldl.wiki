# saldl vs. aria2

I've been asked more than once about the differences between **saldl**
and **aria2**. I will try to document some differences in this page.

## Caveats

1- My knowledge of aria2's internals is very limited.

2- This content of this document is inevitably biased!

3- The information presented here might become outdated with future
   developments in both projects.

## Note

 Features indicated with '**no**' in **saldl** are probably not going
 to be implemented as I consider them out of scope.

 Features indicated with '**N/A**' may or may not be implemented in
 the future. All features not available (yet) in **aria2** are
 indicated this way.

## Protocols

| Protocols                 | aria2                | saldl
|---------------------------|----------------------|--------------------
| Network library           | internal             | libcurl
| Supported protocols       | 5+                   | 22+<sup>(1)</sup>
| TLS/SSL backend choices   | 4+<sup>(2)</sup>     | 10+<sup>(3)</sup>
| HTTP/2                    | N/A<sup>(4)</sup>    | yes<sup>(5)</sup>
| Bittorrent                | yes                  | no
| Multiple Sources          | yes                  | N/A
| Metakink                  | yes                  | N/A

(1) Protocol availability is dependent on libcurl features/libraries
    enabled at build time.

(2) [aria2's HTTPS dependencies](https://github.com/tatsuhiro-t/aria2#dependency).

(3) libcurl's [SSL libraries compared](http://curl.haxx.se/docs/ssl-compared.html) page.

(4) The author of aria2 is actually the author of (lib)nghttp2, the library libcurl
    depends on for HTTP/2 support. But HTTP/2 is still not available in aria2.

(5) Requires libnghttp2-enabled libcurl build.

## Download & Storage Modes

|                      | aria2                             | saldl
|----------------------|-----------------------------------|-----------------------------------
Download in order      | --stream-piece-selector=inorder   | default
Not in order           | default                           | -w / --whole-file
tmp files for chunks   | N/A                               | default
mem bufs for chunks    | yes<sup>1</sup>                   | -m / --memory-buffers<sup>2</sup>
Resume info            | binary                            | plain text
Dry run                | yes                               | yes
Read-only              | N/A                               | yes

(1) aria2 uses a single cache with a size limit (`--disk-cache`). 

(2) saldl uses a memory buffer for each piece/chunk. The buffer is only
    freed after the chunk is finished and merged. This is done
    asychrounsly. If writing to storage becomes slow, the total size
    of memory buffers will dynamically increase instead of slowing down
    the download.

## Interfaces

| Interfaces             | aria2                | saldl
|------------------------|----------------------|-----------------------
| CLI                    | yes                  | yes
| Client/Server (RPC)    | yes                  | no

| CLI features           | aria2                | saldl
|------------------------|----------------------|-----------------------
| Custom status          | yes                  | N/A (on/off)
| Multiline status       | N/A                  | yes
| Inorder progress       | N/A                  | yes
| Colors                 | N/A                  | yes
| Log/Verbosity levels   | yes<sup>(1)</sup>    | yes
| Log to file            | --log=file           | 2>file (using the shell)

(1) aria2c has independent log levels for console (`--console-log-level`)
    and files (`--log-level`).

## HTTP(s) Defaults

TODO

## Design , language ...

## TODO

auto-rename yes no

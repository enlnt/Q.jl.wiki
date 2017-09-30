# Async Notes
## Libuv sample code
The source distribution of libuv comes with a test [test-embed.c](https://github.com/libuv/libuv/blob/9991bb7c62462e3a42aa981883f0e6e404e616d9/test/test-embed.c#L110) demonstrating how to embed a libuv event loop in another loop.

### Overview

The sample app has three main components:

1. An [external](https://github.com/libuv/libuv/blob/9991bb7c62462e3a42aa981883f0e6e404e616d9/test/test-embed.c#L112) loop;
2. The [embed thread](https://github.com/libuv/libuv/blob/9991bb7c62462e3a42aa981883f0e6e404e616d9/test/test-embed.c#L57); and
3. The [embed_async task](https://github.com/libuv/libuv/blob/9991bb7c62462e3a42aa981883f0e6e404e616d9/test/test-embed.c#L60).

The program sets up its components and then [enters the external loop](https://github.com/libuv/libuv/blob/9991bb7c62462e3a42aa981883f0e6e404e616d9/test/test-embed.c#L130): 

```c
  uv_run(&external, UV_RUN_DEFAULT);
```
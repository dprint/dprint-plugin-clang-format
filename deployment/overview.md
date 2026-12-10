Wrapper plugin that formats C, C++, Objective-C, Protocol Buffers, and protobuf
text format code via a Wasm build of
[clang-format](https://clang.llvm.org/docs/ClangFormat.html).

Formats .c, .cc, .cpp, .cxx, .h, .hh, .hpp, .hxx, .m, .mm, .proto, .txtpb,
.textproto, .textpb, and .asciipb files.

## Install and setup

In your project's directory with a dprint.json file, run:

```shellsession
dprint add clang-format
```

This will update your config file to have an entry for the plugin. Then
optionally specify a `"clangFormat"` property to add configuration:

```jsonc
{
  "clangFormat": {
    // clang-format's config goes here
  },
  "plugins": ["npm:@dprint/clang-format@x.x.x"]
}
```

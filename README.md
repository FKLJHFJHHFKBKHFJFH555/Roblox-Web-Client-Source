Roblox Web Client Source
============================
Module: Emscripten-built C++ client, 160,145 functions (387 imported + 160,145 defined), ~97 MB code section,
86 exports (rbx_fs_*, main_loop_iteration, web_client_*, webview_on_*, embind bindings).

Files
  header.dcmp          imports, globals, indirect function table, data segments (raw bytes, escaped)
  functions_000..016   all 160,145 function bodies, 10,000 per file, in function-index order
  function_index.txt   one line per function: signature // func<index>
  exports_decompiled.txt  signatures of the exported functions
  strings.txt          printable strings (>= 8 chars) found in the binary

Notes
  * The module has no "name" section, so internal functions are named f_<letters> by wasm-decompile;
    only imports and exports keep real names. Variables are a, b, c... (locals) and g_a.. (globals).
  * Output is C-like pseudocode, not compilable source. Memory accesses appear as pointer indexing.
  * The module uses the newer WebAssembly exception-handling (exnref / try_table). wasm-decompile renders
    these as TryTable()/ThrowRef(...), which is accurate in content but awkward to read.
  * Produced with WABT 1.0.39 wasm-decompile, one 10,000-function slice at a time (the whole module at once
    does not fit in memory here).

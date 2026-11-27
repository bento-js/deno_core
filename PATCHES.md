# Bento patches to deno_core 0.412.0

This repository is the `deno_core` 0.412.0 crate as published on crates.io (MIT, © the Deno authors), imported unmodified in the first commit. [Bento](https://github.com/bento-js) consumes it through `[patch.crates-io]` with a pinned `rev`. Two behaviors differ from upstream.

## `require()` of an ES module rethrows its own exception

### Change

`ops_builtin.rs`: `op_import_sync` and `op_import_sync_with_source` back CommonJS `require()` of an ES module. Upstream, when the module's evaluation throws, or the module is already in the `Errored` state, the op converts the exception into a serialized `JsError` and throws a new generic error built from its text. Bento's ops instead rethrow the module's own exception object via `scope.throw_exception(module.get_exception())` (helper `rethrow_module_exception`). Cycle, top-level-await, and loading errors are unchanged.

### Why

Node rethrows the original exception from `require(esm)`. The serialized copy loses the error's class. For example, a Node-API addon that is denied loading raises a `NotCapable` permission error, and after `require()` it reads as an ordinary uncaught error, so a runtime cannot report a permission failure as one. Replacing the op from outside the crate through op middleware is not possible because it depends on `pub(crate)` module-map internals.

## A module loader's permission denial keeps its class

### Change

When a `ModuleLoader` fails a resolution or a load with an error whose class is `NotCapable`, three places build that error through the registered JavaScript error builder (`error::to_v8_error`), as an op's error is built, instead of as a native `TypeError` carrying only the message:

- `runtime/bindings.rs`, `import_meta_resolve`: `import.meta.resolve()` throws it.
- `modules/map/dynamic.rs`, `drain_prepare_dyn_imports` and `drain_dyn_imports`: a dynamic `import()` rejects with it, whether the imported module or any module in its graph failed to resolve or load (`CoreError::to_v8_module_error`).
- `runtime/bindings.rs`, `catch_dynamic_import_promise_error`: an instance of the registered `NotCapable` class passes through unchanged rather than being rebuilt as a plain error with `code: 'ERR_MODULE_NOT_FOUND'`.

Every other error keeps upstream's shape: `import.meta.resolve()` still throws a `TypeError`, and a failed `import()` still rejects with a `TypeError` whose `code` is `ERR_MODULE_NOT_FOUND`.

### Why

Under Node's permission model, an `import()` or `import.meta.resolve()` that needs a file the process may not read throws Node's `ERR_ACCESS_DENIED` error, with its `permission` and `resource`. Bento's loader reports such a denial as `NotCapable`, and Bento's JavaScript error builder turns `NotCapable` into Node's error. Upstream drops the class on these paths, so the guest saw a `TypeError` that does not say what was denied. The conversion happens in `pub(crate)` module-map and binding internals that a loader cannot reach.

## Updating

When the pinned Deno crate set changes, import the new published `deno_core` as its own commit, reapply each change (search for `Bento patch`), or delete a patch if upstream keeps the original exception or class.

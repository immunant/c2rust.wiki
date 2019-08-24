This document is to track things that we know the translator can't handle, as well as things it probably won't ever handle.

# Unimplemented

  * `_Complex` types (partially blocked by Rust language)
  * GNU structs that are both packed and aligned (blocked by Rust language: https://github.com/rust-lang/rust/issues/59154)
  * GCC `__atomic_*` builtin functions ([#134](../../issues/134))

# Unimplemented, _might_ be implementable but very low priority

  * `restrict` pointers (Rust has references)
  * function-like macros (simple constant expression macros are translated to `const`)
  * Non x86/64 SIMD function/types and x86/64 SIMD function/types which have no Rust equivalent

# Likely won't ever support

  * __`longjmp`/`setjmp`__ Although there are LLVM intrinsics for these, it is unclear how these interact with Rust (esp. idiomatic Rust). These functions are currently translated to C library calls, which may do what you expect, but no guarantees. YYMV.
  * __jumps into and out of statement expressions__ We support GNU C statement expressions, but we can not handle jumping into or out of these. Both entry and exit into the expression have to be through the usual fall-through evaluation of the expression.

# Nightly Rust Requirements

  * The translator itself requires the nightly listed here: https://github.com/immunant/c2rust/blob/master/rust-toolchain
  * A subset of translated code requires nightly. This is tracked here: https://github.com/immunant/c2rust/issues/46

# Miscellaneous

* LLVM 7 improves support for X86 intrinsics; if you are translating SIMD code, we recommend you use LLVM 7 or later.

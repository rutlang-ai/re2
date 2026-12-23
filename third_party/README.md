Vendored header dependencies (no external downloads are needed to build RE2):

- Containa: https://github.com/clapdb/Containa at 5e07350d6ea1a5f585630f704a39da43f07db946.
  The eight used container headers (including `safecpp_containa.hpp`) are vendored verbatim
  from upstream with no local patches; `-fno-exceptions` support, custom-comparator B-tree
  search, `<cstdlib>` / conditional `<iostream>`, and optional `rutlang-ai/safecpp` hardening
  (`CONTAINA_USE_SAFECPP`, automatically enabled when `RE2_USE_SAFECPP` is defined) are
  included upstream via [clapdb/Containa#76](https://github.com/clapdb/Containa/pull/76).
  RE2 supplies a malloc-based allocator.
  The aliased resize fill-value fix is included upstream via
  [clapdb/Containa#67](https://github.com/clapdb/Containa/pull/67).
  The aliased insertion-value fix is included upstream via
  [clapdb/Containa#68](https://github.com/clapdb/Containa/pull/68).
  The aliased assignment fill-value fix is included upstream via
  [clapdb/Containa#69](https://github.com/clapdb/Containa/pull/69).
- SmallString: https://github.com/clapdb/smallstring at 0f7c50349aad7d7e011f9e477a81fb8529d71465.
  Both `smallstring.hpp` and `safecpp_smallstring.hpp` are vendored verbatim from upstream
  with no local patches; `-fno-exceptions` support, `SMALLSTRING_ENABLE_FMT=0` (removing the
  transitive `fmt` dependency), `malloc` null checks, `assign_inline`, non-integral iterator
  constraints, and optional `rutlang-ai/safecpp` hardening (`SMALLSTRING_USE_SAFECPP`,
  automatically enabled when `RE2_USE_SAFECPP` is defined) are included upstream via
  [clapdb/smallstring#20](https://github.com/clapdb/smallstring/pull/20). The malloc-backed
  `small_string` is used.
  The character-search bounds and aliased-append safety fixes are included upstream via
  [clapdb/smallstring#13](https://github.com/clapdb/smallstring/pull/13) and
  [clapdb/smallstring#14](https://github.com/clapdb/smallstring/pull/14).
  The aliased-insertion and string-view replacement fixes are also included upstream via [clapdb/smallstring#15](https://github.com/clapdb/smallstring/pull/15) and
  [clapdb/smallstring#16](https://github.com/clapdb/smallstring/pull/16).
  The single-pass iterator construction fix is included upstream via
  [clapdb/smallstring#17](https://github.com/clapdb/smallstring/pull/17).
  The aliased iterator assignment fix is included upstream via
  [clapdb/smallstring#18](https://github.com/clapdb/smallstring/pull/18).
  The aliased iterator replacement fix is included upstream via
  [clapdb/smallstring#19](https://github.com/clapdb/smallstring/pull/19).

Each dependency retains its upstream license beside its headers. Updates should rerun the
standalone link test, upstream RE2 tests, sanitizers and the performance comparison.

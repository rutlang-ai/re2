Vendored header dependencies (no external downloads are needed to build RE2):

- Containa: https://github.com/clapdb/Containa at 98db38ee21d1e62d7c39577780acf9b42a647415.
  The eight used container headers (including `safecpp_containa.hpp`) are vendored verbatim
  from upstream with no local patches; `-fno-exceptions` support, custom-comparator B-tree
  search, `<cstdlib>` / conditional `<iostream>`, and optional `rutlang-ai/safecpp` hardening
  (`CONTAINA_USE_SAFECPP`, automatically enabled when `RE2_USE_SAFECPP` is defined) are
  included upstream via [clapdb/Containa#76](https://github.com/clapdb/Containa/pull/76),
  with integer-overflow/init hardening, upgraded `static_vectra`/`small_vectra` + AVX2 SIMD
  primitives, and C++26 saturation arithmetic via
  [clapdb/Containa#77](https://github.com/clapdb/Containa/pull/77),
  [clapdb/Containa#78](https://github.com/clapdb/Containa/pull/78), and
  [clapdb/Containa#79](https://github.com/clapdb/Containa/pull/79).
  RE2 supplies a malloc-based allocator.
  The aliased resize fill-value fix is included upstream via
  [clapdb/Containa#67](https://github.com/clapdb/Containa/pull/67).
  The aliased insertion-value fix is included upstream via
  [clapdb/Containa#68](https://github.com/clapdb/Containa/pull/68).
  The aliased assignment fill-value fix is included upstream via
  [clapdb/Containa#69](https://github.com/clapdb/Containa/pull/69).
- SmallString: https://github.com/clapdb/smallstring at 3c5a04555b694dc04de84bf8b5da306bec62bf93.
  `smallstring.hpp`, `smallstring_core16.hpp`, `tinystring_core.hpp`, and
  `safecpp_smallstring.hpp` are vendored from upstream (with a local 4-line
  `requires (!std::is_integral_v<InputIt>)` guard on `assign`/`insert`/`append`/`replace`
  iterator overloads so calls like `append(1, char_expr)` resolve to `(size_t, Char)`).
  Upgraded to the 16-byte Pure-SSO `small::small_string` (14B inline SSO, zero heap
  header, single-byte offset-15 tag, 4-byte `safecpp::range_u32` size field) via
  [clapdb/smallstring#22](https://github.com/clapdb/smallstring/pull/22),
  [clapdb/smallstring#23](https://github.com/clapdb/smallstring/pull/23), and
  [clapdb/smallstring#24](https://github.com/clapdb/smallstring/pull/24).
  `-fno-exceptions` support, `SMALLSTRING_ENABLE_FMT=0` (removing the transitive `fmt`
  dependency), `malloc` null checks, non-integral iterator constraints, and optional
  `rutlang-ai/safecpp` hardening (`SMALLSTRING_USE_SAFECPP`, automatically enabled when
  `RE2_USE_SAFECPP` is defined) are included upstream. The malloc-backed 16-byte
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

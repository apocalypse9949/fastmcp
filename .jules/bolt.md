## 2024-05-13 - [Docstring Parsing Bottleneck]

**Learning:** `parse_docstring` using `griffe` is a major bottleneck during schema generation and function parsing (~100-150µs per call), completely eclipsing `get_type_hints` which is fast but also called frequently. The cost scales linearly with the number of tools/parameters.

**Action:** Wrap `parse_docstring` in `functools.lru_cache` in `fastmcp/utilities/docstring_parsing.py`. Same for `get_type_hints` in `fastmcp/utilities/types.py` as `cached_get_type_hints` for a robust speedup during server instantiation.

# 1.0.0.Beta3

* Reverse mapping methods must explicitly be tagged as such via `@InheritInverseConfiguration`
* The attribute `@Mapping#target()` is mandatory now; It was possible to specify `ignore()` and `dateFormat()` with `source()` rather than `target()` (assuming both are the same), for consistency reasons now always the target of a mapping has to be specified
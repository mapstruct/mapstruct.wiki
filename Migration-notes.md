This page lists breaking changes (either API or behavioral changes) in MapStruct releases.

# 1.1.0.CR2

tbd.

# 1.1.0.CR1

* The method `getCollectionGetterName` in the SPI `AccessorNamingStrategy` has been deprecated and won't be called by MapStruct anymore. See the [reference documentation](http://mapstruct.org/documentation/1.1/reference/html/index.html#using-spi) for more information about the SPI.

# 1.1.0.Beta2

* No migration concerns

# 1.1.0.Beta1

* Usage of `@Mapping` for *enum mappings* is **deprecated** and leads to a warning message. Please switch to the new annotation `@ValueMapping` in those cases.

# 1.0.0.Final

* No migration concerns

# 1.0.0.CR2

* No migration concerns

# 1.0.0.CR1

* No migration concerns

# 1.0.0.Beta4

* The annotation `@NullValueMapping` was removed. For method-level configuration of the NullValueMappingStrategy, the attribute `nullValueMappingStrategy` was added to `@BeanMapping`, `@IterableMapping` and `@MapMapping` - this is now in alignment with the class level annotations `@Mapper` and `@MapperConfig`.

# 1.0.0.Beta3

* Reverse mapping methods must explicitly be tagged as such via `@InheritInverseConfiguration`
* The attribute `@Mapping#target()` is mandatory now; It was possible to specify `ignore()` and `dateFormat()` with `source()` rather than `target()` (assuming both are the same), for consistency reasons now always the target of a mapping has to be specified
* The processor options are prefixed with "mapstruct." now; I.e. `mapstruct.suppressGeneratorTimestamp`, , `mapstruct.defaultComponentModel` and `mapstruct.unmappedTargetPolicy` are to be used now rather than `suppressGeneratorTimestamp`, `unmappedTargetPolicy` and `defaultComponentModel`
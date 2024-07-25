# Structure

The entry point for the source generator, is `Initialize(IncrementalGeneratorInitializationContext)` [code:](https://github.com/Newex/PartialSourceGen/blob/main/src/Generators/PartialIncrementalSourceGenerator.cs#L126)  method

This method filters out `class`, `struct`, `record` and `record struct` types that have the `PartialAttribute`.

TBD
Add `Generator.with_examples(examples)` combinator for property-based testing.

This method allows users to specify example values that are guaranteed to be
generated exactly once before the underlying generator takes over. This ensures
that important edge cases (like 0, empty string, boundary values) are always
exercised during property tests, regardless of the Randomness state.

Example:
```pony
Generators.u8().with_examples([0; 1; 2])
Generators.string().with_examples([""; "a"; "hello"])
Generators.u8(100, 200).with_examples([0]) // 0 is generated even though underlying range is 100-200
```

The feature addresses issue #4047.
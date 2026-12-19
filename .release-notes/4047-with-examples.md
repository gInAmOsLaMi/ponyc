Add `Generator.with_examples(examples)` combinator for property-based testing.

This method allows users to specify example values that should be generated
with approximately 10% probability during property tests. This ensures that
important edge cases (like 0, empty string, etc.) are regularly exercised.

Example:
```pony
Generators.u8().with_examples([0; 1; 2])
Generators.string().with_examples([""; "a"; "hello"])
```

The feature addresses issue #4047.

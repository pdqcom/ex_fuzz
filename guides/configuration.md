# Configuration

ExFuzz reads its configuration from the `:ex_fuzz` key of your project in `mix.exs`:

```elixir
def project do
  [
    app: :my_app,
    ex_fuzz: [
      corpus_dir: "test/fixtures/fuzz",
      cache_dir: "_build/ex_fuzz/corpus",
      crash_dump_dir: "_build/ex_fuzz"
    ]
  ]
end
```

## Options

* `:corpus_dir` - directory to store failing inputs as seed corpus. Defaults to `"test/fixtures/fuzz"`.
* `:cache_dir` - directory to cache fuzzing progress. Defaults to `"_build/ex_fuzz/corpus"`.
* `:crash_dump_dir` - directory to store crash dumps during fuzzing. Defaults to `"_build/ex_fuzz"`.
* `:exclude` - modules to never instrument. ExFuzz also does not follow calls through them. Defaults to `[]`.
* `:scope` - where instrumentation starts: `:project` (every project module and what the fuzz test calls) or `:test` (only what the fuzz test calls). ExFuzz follows calls from there in both cases. Defaults to `:project`.

Paths are relative to your project's root.

## Excluding modules

ExFuzz instruments your project's modules and every module they call in your dependencies. Exclude a module when instrumenting it fails or is not useful, such as a generated lookup table with tens of thousands of clauses:

```elixir
ex_fuzz: [exclude: [:idna_data]]
```

## Narrowing the scope

By default ExFuzz instruments every module of your project for every fuzz test. In a large project, most of that code is unrelated to the target. Each input then pays for a coverage map of the whole project, and the mutation dictionary fills with unrelated tokens.

`scope: :test` starts from the modules the fuzz test calls and follows their calls only:

```elixir
ex_fuzz: [scope: :test]
```

Code reached only through dynamic dispatch (protocols, `apply/3`, module variables) still runs, but gives the fuzzer no coverage feedback.

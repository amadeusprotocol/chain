# VecPak Elixir binding

This binding exposes the Rust VecPak implementation through a Rustler NIF.
The Mix project is in `nif/`.

From that directory, build the NIF with:

```sh
mix deps.get
mix compile
```

The public module is `VecPak`:

```elixir
encoded = VecPak.encode(%{"name" => "Alice", "age" => 30})
decoded = VecPak.decode(encoded)
```

`VecPak.decode/2` accepts a map of limits. Supported keys are `:max_depth` and
`:max_container_len`; their defaults match the Rust crate. Binary keys may also
be passed as strings. Unknown keys and negative values return an error.

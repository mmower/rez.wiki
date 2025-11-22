
Adding a Lua plugin API

The Rez compiler uses a `%Compilation{}` struct that is passed between a series of phases that transform it. The first phase reads the source, subsequent phases built & manipulate an AST, the final phase writes output.

Rez has a `@pragma` directive that can trigger custom behaviours. For example `@pragma write_hierarchy("hierarchy.ans")` writes out a type hierarchy.

The idea is to allow writing a custom `@pragma` as a Lua script that can modify the `%Compilation{}`.

```
defstruct status: :ok,
            game: nil,
            options: %{},
            phase: nil,
            source: nil,
            source_path: nil,
            path: nil,
            dist_path: nil,
            cache_path: nil,
            content: [],
            id_map: %{},
            type_map: %{},
            type_hierarchy: TypeHierarchy.new(),
            defaults: %{},
            aliases: %{},
            constants: %{},
            schema: nil,
            pragmas: [],
            progress: [],
            errors: []
```

At certain points `content` becomes a list of nodes (e.g. `%Rez.AST.Card{}`, `%Rez.AST.Actor{}`, `%Rez.AST.Inventory{}`, ...) nodes.

So an example would be a pragma (e.g. `@pragma annotate_images`) to iterate all `%Rez.AST.Asset{}` content nodes and pre-processes the images to get them to conform to a certain format and annotate with extra metadata.

This would load "pragmas/annotate_images.lua" and pass the compilation into the Lua script, expecting a modified compilation to be returned.

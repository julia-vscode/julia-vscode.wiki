## Revise.jl

If you want to load [Revise.jl](https://github.com/timholy/Revise.jl) in your `.julia/config/startup.jl` file, you need to use the following formulation, not the one on the [Revise.jl](https://github.com/timholy/Revise.jl) homepage:
```julia
atreplinit() do repl
    @async try
        sleep(0.1)
        @eval using Revise
        @async Revise.wait_steal_repl_backend()
    catch
        @warn("Could not load Revise.")
    end
end
```

## OhMyREPL.jl

When sending code to the REPL, [OhMyREPL.jl](https://github.com/KristofferC/OhMyREPL.jl) may intercept opening parentheses and autocomplete the closing parenthesis at the end of the same line. This means that if you execute code like this:

```julia
string(1,
       2,
       3)
```

it will appear in the REPL like this:

```julia
julia> string(1,)
1

julia>        2,
(2,)

julia>        3)
ERROR: syntax: extra token ")" after end of expression
```

The workaround is to disable bracket autocompletion after you load OhMyREPL:

```julia
OhMyREPL.enable_autocomplete_brackets(false)
```
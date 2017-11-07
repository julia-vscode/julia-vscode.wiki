# Revise.jl

If you want to load [Revise.jl](https://github.com/timholy/Revise.jl) in your ``.juliarc.jl`` file, you need to use the following formulation, not the one on the [Revise.jl](https://github.com/timholy/Revise.jl) homepage:
````julia
atreplinit() do REPL
    @schedule begin
        sleep(0.1)
        try
            @eval using Revise
        catch err
            warn("Could not load Revise.")
        end
    end
end
````
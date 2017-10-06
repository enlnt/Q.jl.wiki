# juliapy

Let's figure out how precompilation is handled in juliapy.

```shell
export PYCALL_LIBJULIA_PATH=$(julia -e 'print(joinpath(dirname(JULIA_HOME),"lib"))')
export PYCALL_JULIA_HOME=$(julia -e 'print(JULIA_HOME)')
export PYJULIA_IMAGE_FILE=$(julia -e "print(unsafe_string(Base.JLOptions().image_file))")
```

```
(3) a-imac:~ a$ $VIRTUAL_ENV/lib/python3.6/site-packages/julia/fake-julia/julia -q
julia>
```
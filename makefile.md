```
HH := $(shell seq -w 0 23)
raw: $(addsuffix .raw,$(addprefix 0915/,$(HH)))

0915/%.raw:
        @echo $@
        @mkdir -p 0915
        @touch $@
```
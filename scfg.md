SCFG stands for simple CFG. It is a simplified version of CFG, i.e. it has only declarations and comments (no sections). SCFG can be used for simple applications which don't require a section-based config file or those which have to use a lightweight library.  

SCFG supports 3 datatypes: `string`, `number (long)` and `boolean`.

###string
Strings can be created using double quotes:
```
string = "this is a string"
```
Currently strings cannot contain special characters inside of them (`\t`, `\n`, `\"`) but this is going to be fixed later.

###numbers
All numbers are presented as `long` in C. I am planning to add possibility to write `num='a'`, which will store numerical representation of `a` inside `num`.

###booleans
Booleans can be either `true` or `false`. They can be initialized using the appropriate keywords:
```
# All of these initializations are correct
true1 = true
true2 = True
true3 = TRUE

false1 = false
false2 = False
false3 = FALSE
```

###comments
Comments are created by putting a `#`.
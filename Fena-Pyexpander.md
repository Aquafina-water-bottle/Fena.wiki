This section covers two different topics: Fena's syntax for pyexpander and pyexpander itself.

# Pyexpander syntax
Pyexpander, in short, is a preprocessor language that allows you to pretty much directly inject python code into.
Anything with a dollar sign is generally going to be used by pyexpander's syntax.

In general, the normal pyexpander syntax requires you to define keywords to indicate the end of a compound statement.
For example, a python `for` loop in pyexpander would look like this:
```
$for(x in range(5))
    hello this is $(x)
$endfor
```
and it would output the following:
```
    hello this is 0
    hello this is 1
    hello this is 2
    hello this is 3
    hello this is 4
```

When injecting pure python code, you normally have to define it thusly:
```
$py(
hello = "this is python code"
print(hello)
)
```

# Fena-pyexpander syntax
Instead of having to define a keyword at the end of a compound, Fena allows pyexpander to detect for tab spaces.
To enable this, the top line must end with a colon `:`, otherwise the regular pyexpander syntax can be used.
Also, the tabulation in the compound will be reduced by one so proper indentation can be followed for both the Fena language and the Fena pyexpander language.

For example, a python `for` loop in Fena pyexpander would look like this:
```
$for(x in range(5)):
    hello this is $(x)
```
and it would output the following:
```
hello this is 0
hello this is 1
hello this is 2
hello this is 3
hello this is 4
```

## Rationale for Fena-pyexpander
The biggest rationale for this change is because of how not elegant the regular pyexpander code looks with Fena's tabulated code.
For example, here is a nested for loop with regular pyexpander:
```
$for(num in range(5))
!mfunc add_$(num):
    $for(x in range(5))
    say $(num + x)
    $endfor
$endfor
```

while a nested for loop with Fena pyexpander would look like this with the same output as the above:
```
$for(num in range(5)):
    !mfunc add_$(num):
        $for(x in range(5)):
            say $(num + x)
```

Not only are there fewer lines, but all indentation is matched with the Fena language.



A variable is a "holding bin" for the output of a filter.

Normally, a filter outputs data to the next filter. However, this data can be "redirected" to a variable using `=>`, where it can be held until needed. When a filter's output is redirected, that filter's input is simply passed through to the next filter, unchanged, as if the filter never existed. For example:

```
Text.ReplaceAll -text:"James Bond"
Text.Prepend -prefix:"My name is " => $introduction
Text.Append -suffix:" 007"
```

In this example, the input is set in step #1 to "James Bond." In step #2, the phrase "My name is " is prepended, then the result is _redirected_ to a variable -- or "holding bin" -- called `$introduction`. The original input -- just "James Bond" -- continues, unchanged, to step #3.

The variable can be retrieved later and passed as the value of an argument:

```
Text.Append -suffix:$introduction
```

Variables always start with the dollar sign: `$`. A variable, once set, retains its value until that value is changed or cleared. In the example above, the value of the `$introduction` variable is used for the `suffix` argument, but the value is still retained in `$introduction` and can be used again later if desired.

Some filters take the names of variables as arguments. For example:

```
Core.SetVar -var:name -value:"James Bond"
```

In these cases, _you do not prefix the variable name with a dollar sign_. This is because the engine interprets the dollar sign as "replace this with the value of the variable."  Consider:

```
# WARNING: This is not correct
Core.SetVar -var:$name -value:"James Bond"
```

In this case, the engine would attempt to replace `$name` with the value of that variable...which hasn't been set yet.

In general, whenever you see a variable name prefaced with the dollar sign, think "I am intending to move data into or out of this variable." When you don't use the dollar sign, think "I'm just referring to the name of this variable."

Variables must be initialized before use.

```
Core.InitVar -var:name
```

This will create the variable `name` and set it to an empty value. It can be safely used from there.
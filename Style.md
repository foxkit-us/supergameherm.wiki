SuperGameHerm uses rather rigorous coding conventions, which all pull requests and new code must follow. Existing code should be modified to conform to this guide, for consistency reasons.

# Indent

Tabs. **No spaces**. We use 8-space tabs, we suggest you do the same. Line continuations are indented by one level, unless clarity requires it.

Many editors have a default where `case` statements are indented by one level; this is discouraged. Use the following form:

```C
switch(foo)
{
case 1:
	foo;
case 2:
	bar;
default:
	break;
}
```

Indentation in braces is always increased by one level. Try to avoid nesting more than a few deep.

When spliting a line, add an indent to the split; in case you have to split one line into multiple lines, only indent one level for each.

# Braces

Allman style. Braces go on their own line, always, indented the same as the statement above. Some existing code may have `} else {`; this is strongly discouraged, as it is inconsistent.

To avoid dangling else problems, you must always use braces with `if` statements. No exceptions. No matter if there is one condition, even. Experience has shown that the common idiom results in hard to track down bugs if the conditional later needs to expand. Same story with loops.

# Preprocessor

It is encouraged to indent preprocessor directives after a conditional like so, unless a loss of clarity would result:

```C
#ifdef foo
#	define loldongs
#endif //foo
```

At every `#endif`, use a comment to show what ifdef it belonged to, for clarity's sake.

# Prototypes

Don't use variable names in prototypes, they're useless. Ensure you split long prototypes.

# Constructions to avoid

Do not use VLA's - they are not portable to C++ compilers, and their use with untrusted input is dubious (it could result in stack overflow). Given that most VLA's will be used with parameters, it cannot usually be ensured that the input is trusted.

No `struct` VLA's - they are a GNU abomination. C99 flexible struct members are ok.

No semicolons after braces, except in `struct`, `union`, `typedef`, and `enum` declarations.

It is encouraged, but not required, to prefer `enum` over `#define`'d constants.

`for(vartype x = ...` is prohibited, as it breaks the build on Visual Studio, which will result in @awilfox breaking a blood vessel.

Try to prevent your lines from spilling over 80 characters.
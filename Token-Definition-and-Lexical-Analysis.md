The specification for the inbuilt lexical analyzer is determined by a combination of the token definitions and skip definitions.  Currently, the lexical analyzer does not offer a _nested_ input capability but a facility to inject text into the input stream from semantic action code (see [[Semantic Action Code]]) is planned for the future and this should be a sufficiently powerful mechanism to fill this gap without unnecessarily complicating the lexical analyzer.

## Token Definitions
There are two forms of token definition, literal token definition and regex token definition, with the following syntax:
```
literal_token: "%token" <token name> <literal pattern>
regex_token: "%token" [<field name>] <token name> <regular expression pattern>
```
where the _token name_ is legal D identifier which will be used as the name of an enumerated value to identify the token in the generated code.  The _literal pattern_ in the literal token definition is text within a pair of double quotes, e.g. __"+="__, and the _regular expression pattern_ in the regex token pattern is a __std.regex__ compliant pattern contained within parenthesis, e.g. __([0-9]+)__. 

Where present, the optional _field name_ component should be the name of a previously declared _field_ (see [[Grammar Symbol Attributes]]) enclosed in angle brackets, e.g. __\<value\>__, and is used during lexical analysis to set the appropriate field in tokens' attributes.

The following snippet illustrates these points:
```
%field double value

%token PLUS "+"
%token <value> NUMBER ([0-9]+(.[0-9]+){0, 1})
%token ID ([a-zA-Z]+)
```
## Skip Definitions
The _skip_ definitions complement the token definitions in specifying the lexical analyzer and are specified by:
```
skip_definition: %skip <regular expression>
```
where _regular expression_ is a __std.regex__ compliant pattern contained within parenthesis.
For example, the skip definitions:
```
%skip (/\*(.|[\n\r])*?\*/)
%skip (//[^\n\r]*)
```
would cause the lexical analyzer to skip D comments and:
```
%skip (\s+)
```
would cause it to skip white space.
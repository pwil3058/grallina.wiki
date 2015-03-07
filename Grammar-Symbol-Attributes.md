Grammar symbols (both tokens and the non terminal symbols defined in the rules section) have attributes that may be accessed within predicate and semantic action code.  These attributes are represented by a D _struct_ 
object with some predefined fields and others that my be defined using the _%field_ definition:
```
field_definition: "%field" <field type identifier> <field name> [<conversion function>].
```
For example, the definitions:
```
%field  double value
%field  string id
```
would result in the `struct`:
```
struct DDAttributes {
    DDCharLocation ddLocation;
    string ddMatchedText;
    union {
        DDSyntaxErrorData ddSyntaxErrorData;
        double value;
        string id;
    }
}
```
being defined to hold symbols' attributes.
## Predefined Attribute Fields
As can be seen from the above example there are three predefined fields:
 0. __ddLocation__ contains information about the location within the input text where the token appears (in the case where the object to which the attributes belong is a token) or (in the normal case) where the first token in its formation appears in the case of the object being a non terminal symbol,
 0. __ddMatchedText__ contains the actual text that was matched when identifying the token (in the case where the object to which the attributes belong is a token) or (in the normal case) the first token in its formation appears in the case of the object being a non terminal symbol, and
 0. __ddSyntaxErrorData__ which is set for the special error recovery symbol _%error_ and contains data about the syntax error such as where in the input it occurred, the token that triggered the error and a list of the tokens in the set of tokens that the parser was expecting (see [[Error Recovery]] for more details).

The proviso _(in the normal case)_ above alludes to the fact that it is possible for the user to alter this behaviour by assigning different values to these fields within the semantic action code (see [[Semantic Action Code]]) for more details.
## Field Type Identifier
At the moment, the field type must be specified using an identifier that starts with a letter and only contains letters, digits and underscore characters.  This not seen as a debilitating restriction as D's _alias_ statement can be used in the _preamble_ portion of the specification to enable the use of arbitrarily complex types in the attributes structure.
## Conversion Function
As part of the lexical analysis, the attribute value of tokens will be set appropriately if the token is associated with a field name during its definition (see [[Token Definition and Lexical Analysis]]).  If it is specified the optional _conversion function_ will be used for this purpose and should take a string as its sole argument and return a value of the appropriate type.  In the absence of a _conversion function_,
the __to!(fieldType)()__ function will be used.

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
being defined to hold a symbol's attributes.
## Predefined Attribute Fields
As can be seen from the above example there are three predefined fields:
 0. __ddLocation__ contains information about the location within the input text where the token appears (in the case where the object to which the attributes belong is a token) or (in the normal case) where the first token in its formation appears in the case of the object being a non terminal symbol,
 0. __ddMatchedText__ contains the actual text that was matched when identifying the token (in the case where the object to which the attributes belong is a token) or (in the normal case) the first token in its formation appears in the case of the object being a non terminal symbol, and
 0. __ddSyntaxErrorData__ which is set for the special error recovery symbol _%error_ and contains data about the syntax error such as where in the input it occurred, the token that triggered the error and a list of the tokens in the set of tokens that the parser was expecting see [[Error Recovery]] for more details.

The proviso _(in the normal case)_ above alludes to the fact that it is possible for the user to alter this behaviour by assigning different values to these fields within the semantic action code (see [[Semantic Action Code]]) for more details.

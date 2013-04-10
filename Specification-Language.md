    specification: [preamble] definitions "%%" production_rules. 
    preamble: "%{ <arbitrary D code> "%}".
    definitions: [field_definitions] token_definitions [skip_definitions] [precedence_definitions]
    field_definitions: {"%field" <field type> <field name> [<conversion function>]}
    token_definitions: {"%token" ["<"<field name>">"] <token name> <lexical pattern>}
    skip_definitions: {"%skip" <regular expression>}
    precedence_definitions: {("%left"|"%right"|"%nonassoc") <list of tokens or tags>}
    production_rules: {left_hand_side ":" right_hand_side {"|" right_hand_side} "."}
    right_hand_side: [<list of grammar symbols>] [predicate] [precedence] [semantic_action].
    predicate: "?(" <D boolean expression> "?)".
    precedence: "%prec" <tag or token>.
    semantic_action: "!{" <D code> "!}".

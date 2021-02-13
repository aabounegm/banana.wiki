The following grammar represents the syntax of our language:
```ebnf
Program     ::= { Statement }
Statement   ::= VarDecl | VarAssign | IfStatement | WhileLoop | Print

VarDecl     ::= 'var', Identifier, ':', Type
Type        ::= 'num' | 'array', IntegerLiteral, Type

VarAssign   ::= Identifier, ':=', Expression

IfStatement ::= 'if', Expression, 'then', { Statement }, ['else', { Statement }], 'end'
WhileLoop   ::= 'while', Expression, 'loop', { Statement }, 'end'

Print       ::= 'print', '(', Expression, ')'

Expression  ::= Relation, { ('and' | 'or'), Relation }
              | 'not', Relation
Relation    ::= Relational, [ ('=', '/=', '<' | '>', '>=', '<=') , Relational ]
Relational  ::= Term, { ('+' | '-'), Relational }
Term        ::= Factor, { ('*' | '/'), Term }
Factor      ::= '(', Expression, ')' | NumberLiteral | Identifier | Identifier, '[', Expression, ']'

Identifier  ::= [_a-zA-Z][_a-zA-Z0-9]*
```
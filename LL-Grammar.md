### Grammar
```lang-none
PROGRAM → VAR_DECLR FUNC COMPOUND_STMT .

VAR_DECLR → var VAR_DEF
VAR_DECLR → ε
VAR_DEF → id : type ; VAR_DEFN
VAR_DEFN → id : type ; VAR_DEFN
VAR_DEFN → ε

FUNC → function id PARAM_DEF_LIST : type ; FORWARD FUNC
FUNC → ε
FORWARD → forward ;
FORWARD → VAR_DECLR COMPOUND_SEMICOLON_STMT

PARAM_DEF_LIST → ( PARAMS_DEF )
PARAMS_DEF → id : type PARAMS_DEF_N
PARAMS_DEF → ε
PARAMS_DEF_N → ; id : type PARAMS_DEF_N
PARAMS_DEF_N → ε

TERM_LIST → ( TERMS )
TERMS → term TERMS_N
TERMS_N → , term TERMS_N
TERMS_N → ε

COMPOUND_STMT → begin STMT_E end
COMPOUND_SEMICOLON_STMT → COMPOUND_STMT ;
STMT_LIST → ε
STMT_LIST → ; STMT STMT_LIST
STMT_E → STMT STMT_LIST
STMT_E → ε
STMT → id := EXPR
STMT → if EXPR then COMPOUND_STMT IF_N
STMT → while EXPR do COMPOUND_STMT
STMT → repeat STMT STMT_LIST until EXPR 
STMT → COMPOUND_STMT
STMT → readln ( id )
STMT → write TERM_LIST

IF_N → else COMPOUND_STMT
IF_N → ε
```
### [Grammar Tool](http://mdaines.github.io/grammophone/)
```lang-none
PROGRAM -> VAR_DECLR FUNC COMPOUND_STMT .
VAR_DECLR -> var VAR_DEF .
VAR_DECLR ->  .
VAR_DEF -> id : type ; VAR_DEFN .
VAR_DEFN -> id : type ; VAR_DEFN .
VAR_DEFN ->  .
FUNC -> function id PARAM_DEF_LIST : type ; FORWARD FUNC .
FUNC ->  .
FORWARD -> forward ; .
FORWARD -> VAR_DECLR COMPOUND_SEMICOLON_STMT .
PARAM_DEF_LIST -> ( PARAMS_DEF ) .
PARAMS_DEF -> id : type PARAMS_DEF_N .
PARAMS_DEF ->  .
PARAMS_DEF_N -> ; id : type PARAMS_DEF_N .
PARAMS_DEF_N ->  .
TERM_LIST -> ( TERMS ) .
TERMS -> term TERMS_N .
TERMS_N -> , term TERMS_N .
TERMS_N-> .
COMPOUND_STMT -> begin STMT_E end .
COMPOUND_SEMICOLON_STMT -> COMPOUND_STMT ; .
STMT_LIST ->  .
STMT_LIST -> ; STMT STMT_LIST .
STMT_E -> .
STMT_E -> STMT STMT_LIST.
STMT -> id := EXPR .
STMT -> if EXPR then COMPOUND_STMT IF_N .
STMT -> while EXPR do COMPOUND_STMT .
STMT -> repeat STMT STMT_LIST until EXPR .
STMT -> COMPOUND_STMT .
STMT -> readln ( id ) .
STMT -> write TERM_LIST .

IF_N -> else COMPOUND_STMT .
IF_N ->  .
```

### Expressions
```
EXPR → var // 1 token

EXPR → - EXPR // 2+++ tokens
EXPR → not EXPR // 2+++ tokens

/* 3 tokens */
EXPR → ( EXPR )
EXPR → EXPR * EXPR
EXPR → EXPR / EXPR
EXPR → EXPR and EXPR
EXPR → EXPR + EXPR
EXPR → EXPR - EXPR
EXPR → EXPR or EXPR
EXPR → EXPR xor EXPR
EXPR → EXPR < EXPR
EXPR → EXPR > EXPR
EXPR → EXPR <= EXPR
EXPR → EXPR >= EXPR
EXPR → EXPR = EXPR
EXPR → EXPR <> EXPR

EXPR → func ( ) // 3 tokens
EXPR → func ( arg ) // 4 tokens
EXPR → func ( arg , arg ) // 6 tokens
EXPR → func ( arg , arg , arg ) // 8 tokens

```
### Precedence table OUTDATED

|    | + | - | * | / | < | > | <= | >= | = | <> | ( | ) | f | , | $ | var |
|:--:|:-:|:-:|:-:|:-:|:-:|:-:|:--:|:--:|:-:|:--:|:-:|:-:|:-:|:-:|:-:|:---:|
| +  | > | > | < | < | > | > | >  | >  | > | >  | < | > | > | > | < |  <  |
| -  | > | > | < | < | > | > | >  | >  | > | >  | < | > | > | > | < |  <  |
| *  | > | > | > | > | > | > | >  | >  | > | >  | < | > | > | > | < |  <  |
| /  | > | > | > | > | > | > | >  | >  | > | >  | < | > | > | > | < |  <  |
| <  | < | < | < | < | > | > | >  | >  | > | >  | < | > | > | > | < |  <  |
| >  | < | < | < | < | > | > | >  | >  | > | >  | < | > | > | > | < |  <  |
| <= | < | < | < | < | > | > | >  | >  | > | >  | < | > | > | > | < |  <  |
| >= | < | < | < | < | > | > | >  | >  | > | >  | < | > | > | > | < |  <  |
| =  | < | < | < | < | > | > | >  | >  | > | >  | < | > | > | > | < |  <  |
| <> | < | < | < | < | > | > | >  | >  | > | >  | < | > | > | > | < |  <  |
| (  | < | < | < | < | < | < | <  | <  | < | <  | < | = | = |   | < |  <  |                                               
| )  | > | > | > | > | > | > | >  | >  | > | >  |   | > | > | > |   |     |
| f  |   |   |   |   |   |   |    |    |   |    | = |   |   |   |   |     |
| ,  | < | < | < | < | < | < | <  | <  | < | <  | < | = | = |   | < |  <  |
| $  | < | < | < | < | < | < | <  | <  | < | <  | < |   |   |   | < |  <  |
|var | > | > | > | > | > | > | >  | >  | > | >  |   | > | > | > |   |     |

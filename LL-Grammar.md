### Grammar
```lang-none
S → VAR_DECLR FUNC MAIN
MAIN → begin STMT_LIST end .

VAR_DECLR → var VAR_DEF
VAR_DECLR → ε
VAR_DEF → id : type ; VAR_DEF
VAR_DEF → ε

FUNC → function id PARAM_LIST : type ; FORWARD FUNC
FUNC → ε
FORWARD → forward ;
FORWARD → VAR_DECLR FUNC_STMT

PARAM_LIST → ( PARAMS )
PARAMS → id : type PARAMS_N
PARAMS → ε
PARAMS_N → ; id : type PARAMS_N
PARAMS_N → ε

FUNC_STMT → begin STMT STMT_LIST end ;
COMPOUND_STMT → begin STMT STMT_LIST end
STMT_LIST → ε
STMT_LIST → ; STMT STMT_LIST

STMT → id := EXPR
STMT → if EXPR then COMPOUND_STMT IF_N
STMT → while EXPR do COMPOUND_STMT
STMT → ε

IF_N → elseif EXPR then COMPOUND_STMT IF_N
IF_N → else COMPOUND STMT
IF_N → ε
```
### [Grammar Tool](http://mdaines.github.io/grammophone/)
```lang-none
S -> VAR_DECLR FUNC MAIN .
MAIN -> begin STMT_LIST end .
VAR_DECLR -> var VAR_DEF .
VAR_DECLR ->  .
VAR_DEF -> id : type ; VAR_DEF .
VAR_DEF ->  .
FUNC -> function id PARAM_LIST : type ; FORWARD FUNC .
FUNC ->  .
FORWARD -> forward ; .
FORWARD -> VAR_DECLR FUNC_STMT .
PARAM_LIST -> ( PARAMS ) .
PARAMS -> id : type PARAMS_N .
PARAMS ->  .
PARAMS_N -> ; id : type PARAMS_N .
PARAMS_N ->  .
FUNC_STMT -> begin STMT STMT_LIST end ; .
COMPOUND_STMT -> begin STMT STMT_LIST end .
STMT_LIST ->  .
STMT_LIST -> ; STMT STMT_LIST .
STMT -> id := EXPR .
STMT -> if EXPR then COMPOUND_STMT IF_N .
STMT -> while EXPR do COMPOUND_STMT .
STMT ->  .
IF_N -> elseif EXPR then COMPOUND_STMT IF_N .
IF_N -> else COMPOUND STMT .
IF_N ->  .
```



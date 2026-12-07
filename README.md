# EX-3: RECOGNITION OF A VALID ARITHMETIC EXPRESSION USING YACC

**Name:** RISHI BALA KARTHICK K  
**Register Number:** 212225040337  
**Department:** Computer Science and Engineering  
**Date:** 07-12-2026

---

## AIM

To write a YACC program to recognize a valid arithmetic expression that uses the operators `+`, `-`, `*`, and `/`.

## ALGORITHM

1. Start the program.
2. Create a LEX program and save it with the `.l` extension.
3. In the LEX program, write the translation rules to recognize numbers, identifiers, arithmetic operators, and parentheses.
4. Create a YACC program and save it with the `.y` extension.
5. Define grammar rules in the YACC program to recognize valid arithmetic expressions.
6. Compile the LEX program using the FLEX compiler to generate `lex.yy.c`.

   Example: `flex filename.l`

7. Compile the YACC program using the BISON compiler to generate `y.tab.c` and `y.tab.h`.

   Example: `bison -dy filename.y`

8. Compile the generated C files using the GCC compiler.

   Example: `gcc y.tab.c lex.yy.c -w -o output.exe`

9. Execute the generated executable file.
10. Enter an arithmetic expression as input and verify whether it is valid or invalid.
11. Stop the program.

---

## PROGRAM

### LEX PROGRAM

**File Name: exp3_0337.l**

```c
%{
#include "y.tab.h"
#include <stdio.h>
%}

%%

[0-9]+                  { return NUMBER; }
[a-zA-Z][a-zA-Z0-9]*    { return ID; }

"+"     { return '+'; }
"-"     { return '-'; }
"*"     { return '*'; }
"/"     { return '/'; }
"("     { return '('; }
")"     { return ')'; }

[ \t]   ;
\n      return 0;

.       return yytext[0];

%%

int yywrap()
{
    return 1;
}
```

### YACC PROGRAM

**File Name: exp3_0337.y**

```c
%{
#include <stdio.h>
#include <stdlib.h>

int yylex();
void yyerror(const char *s);

int valid = 1;
%}

%token NUMBER ID

%%

statement:
        expr
        {
            if(valid)
                printf("\nValid Arithmetic Expression\n");
        }
        ;

expr:
        expr '+' term
      | expr '-' term
      | term
      ;

term:
        term '*' factor
      | term '/' factor
      | factor
      ;

factor:
        '(' expr ')'
      | NUMBER
      | ID
      ;

%%

int main()
{
    printf("Enter Expression:\n");
    yyparse();
    return 0;
}

void yyerror(const char *s)
{
    valid = 0;
    printf("\nInvalid Arithmetic Expression\n");
}
```

---

## COMPILATION AND EXECUTION

**Step 1: Generate the LEX output file**

```powershell
flex exp3_0337.l
```

**Step 2: Generate the YACC output files**

```powershell
bison -dy exp3_0337.y
```

**Step 3: Compile the generated C files**

```powershell
gcc y.tab.c lex.yy.c -w -o exp3_0337.exe
```

**Step 4: Execute the program**

```powershell
.\exp3_0337.exe
```

---

## OUTPUT

### 1. Valid Arithmetic Expression

<img width="1917" height="297" alt="image" src="https://github.com/user-attachments/assets/9d3af39e-f63c-455e-9665-bdb697192d42" />

### 2. Invalid Arithmetic Expression

<img width="1917" height="393" alt="image" src="https://github.com/user-attachments/assets/02d16015-8b3a-4314-a80e-a77fa2c39e1e" />

---

## RESULT

Thus, a YACC program to recognize a valid arithmetic expression using the operators `+`, `-`, `*`, and `/` was successfully executed, and the output was verified.

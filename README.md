# Cgpa_Calculator_Using_Flex_and_Bison

### Developed By:Srinivas J

### Reg. No:212225230276

### Team Members:

#### Srinivas J (212225230276)
#### Sivaprasath B (212225230268)
#### Infant Vijay A (212225240052)
#### Karan Kumar K (212225040171)


### Aim
To develop a menu-driven CGPA Calculator using Flex and Bison that accepts grades and credits for multiple semesters and calculates semester GPA and final CGPA.

## Software Requirements
- Operating System: Windows
- Programming Language: C
- Lexical Analyzer: Flex (WinFlexBison)
- Parser Generator: Bison
- Compiler: GCC

## Algorithm

1. Start the program.
2. Display the menu options:
   - 1 – Add Subject
   - 2 – Next Semester
   - 3 – Finish Program
3. If option 1 is selected, accept the subject grade and credit.
4. Convert the grade into its corresponding grade point.
5. Calculate the weighted grade points and total credits.
6. If option 2 is selected, calculate and display the semester GPA.
7. If option 3 is selected, calculate and display the final CGPA.
8. Stop the program.

## Grade Point Mapping

| Grade | Grade Point |
|---|---:|
| O | 10 |
| A+ | 9 |
| A | 8 |
| B+ | 7 |
| B | 6 |
| C | 5 |
| P | 4 |
| F | 0 |

## Formula

**GPA:**

GPA = Σ (Grade Point × Credit) / Σ Credit

**CGPA:**

CGPA = Total Weighted Grade Points / Total Credits

## Program:

#### cgpa_276.l

```lex
%{
#include "cgpa_276.tab.h"
#include <stdlib.h>
#include <string.h>
#include <stdio.h>
%}

%option noyywrap

%x SUBJECT

%%

<INITIAL>^[ \t]*1[ \t]*\r?\n {
    BEGIN(SUBJECT);
    return MENU1;
}

<INITIAL>^[ \t]*2[ \t]*\r?\n {
    return MENU2;
}

<INITIAL>^[ \t]*3[ \t]*\r?\n {
    return MENU3;
}

<SUBJECT>(O|A\+|A|B\+|B|C|P|F) {
    strcpy(yylval.grade, yytext);
    return GRADE;
}

<SUBJECT>[0-9]+ {
    yylval.credit = atoi(yytext);
    return CREDIT;
}

<SUBJECT>\r?\n {
    BEGIN(INITIAL);
    return EOL;
}

[ \t]+ ;

<INITIAL>\r?\n ;

. {
    printf("Invalid input!\n");
}

%%
```

#### cgpa_276.y

```lex
%{
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int yylex(void);
void yyerror(const char *s);

float sem_points = 0;
int sem_credits = 0;

float total_points = 0;
int total_credits = 0;
int semester = 1;

float grade_to_point(char grade[])
{
    if(strcmp(grade,"O")==0) return 10;
    if(strcmp(grade,"A+")==0) return 9;
    if(strcmp(grade,"A")==0) return 8;
    if(strcmp(grade,"B+")==0) return 7;
    if(strcmp(grade,"B")==0) return 6;
    if(strcmp(grade,"C")==0) return 5;
    if(strcmp(grade,"P")==0) return 4;
    if(strcmp(grade,"F")==0) return 0;

    return 0;
}
%}

%union {
    char grade[4];
    int credit;
}

%token MENU1 MENU2 MENU3 EOL
%token <grade> GRADE
%token <credit> CREDIT

%%

program:
    /* empty */
    | program command
    ;

command:

    MENU1 GRADE CREDIT EOL
    {
        float point = grade_to_point($2);

        sem_points += point * $3;
        sem_credits += $3;

        printf("Subject added successfully!\n");
    }

    |

    MENU2
    {
        if(sem_credits > 0)
        {
            float gpa = sem_points / sem_credits;

            printf("\nSemester %d GPA = %.2f\n",
                   semester, gpa);

            total_points += sem_points;
            total_credits += sem_credits;

            sem_points = 0;
            sem_credits = 0;

            semester++;
        }
        else
        {
            printf("No subjects entered!\n");
        }
    }

    |

    MENU3
    {
        if(sem_credits > 0)
        {
            float gpa = sem_points / sem_credits;

            printf("\nSemester %d GPA = %.2f\n",
                   semester, gpa);

            total_points += sem_points;
            total_credits += sem_credits;
        }

        if(total_credits > 0)
        {
            float cgpa = total_points / total_credits;

            printf("\nFinal CGPA = %.2f\n", cgpa);
        }
        else
        {
            printf("\nNo subjects entered!\n");
        }

        printf("Program terminated.\n");

        YYACCEPT;
    }
    ;

%%

void yyerror(const char *s)
{
    printf("Invalid input: %s\n", s);
}

int main()
{
    printf("================================\n");
    printf("       CGPA CALCULATOR\n");
    printf("================================\n");

    printf("\nMenu Options:\n");
    printf("1 - Add Subject\n");
    printf("2 - Next Semester\n");
    printf("3 - Finish Program\n");

    printf("\nEnter your choices:\n");

    yyparse();

    return 0;
}
```

## Output:

<img width="1251" height="893" alt="Screenshot 2026-12-09 194519" src="https://github.com/user-attachments/assets/01b65a0c-be3a-4b23-8126-8c88fb45a507" />


## Result

Thus, the CGPA Calculator was successfully implemented using Flex and Bison. The program accepts grades and credits for multiple semesters and calculates the semester GPA and final CGPA using a menu-driven interface.

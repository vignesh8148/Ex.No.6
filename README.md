# Ex.No.6 – AI-ASSISTED PROGRAMMING AND DEBUGGING

### DATE: 6/12/26
### REGISTER NUMBER: 212225040318

# AIM : Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

## 1. APPLICATION TITLE

**Student Marks Calculator**

## 2. EXPLANATION

The Student Marks Calculator is a simple application used to calculate the total marks, average and grade of a student.

AI tools such as ChatGPT, Google Gemini and Claude are used to generate program code, identify errors and improve the quality of the code.

## 3. PERSONA PATTERN

**Prompt:**

"Act as an experienced software programmer. Develop a Student Marks Calculator application using Python, C and Java. The program should accept five subject marks, calculate the total and average, and display the student's grade. Provide simple and error-free code with proper explanations."

## 4. PYTHON PROGRAM

```python
marks = []

for i in range(5):
    mark = int(input("Enter mark: "))
    if mark < 0 or mark > 100:
        print("Invalid mark")
        exit()
    marks.append(mark)

total = sum(marks)
average = total / 5

if average >= 90:
    grade = "A"
elif average >= 75:
    grade = "B"
elif average >= 50:
    grade = "C"
else:
    grade = "Fail"

print("Total:", total)
print("Average:", average)
print("Grade:", grade)
```

**Sample Output:**

```text
Enter mark: 90
Enter mark: 85
Enter mark: 80
Enter mark: 95
Enter mark: 90

Total: 440
Average: 88.0
Grade: B
```

## 5. C PROGRAM

```c
#include <stdio.h>

int main()
{
    int marks[5], total = 0;
    float average;
    char grade;

    for(int i = 0; i < 5; i++)
    {
        printf("Enter mark: ");
        scanf("%d", &marks[i]);

        if(marks[i] < 0 || marks[i] > 100)
        {
            printf("Invalid mark");
            return 0;
        }

        total += marks[i];
    }

    average = total / 5.0;

    if(average >= 90)
        grade = 'A';
    else if(average >= 75)
        grade = 'B';
    else if(average >= 50)
        grade = 'C';
    else
        grade = 'F';

    printf("Total: %d\n", total);
    printf("Average: %.2f\n", average);
    printf("Grade: %c\n", grade);

    return 0;
}
```

## 6. JAVA PROGRAM

```java
import java.util.Scanner;

class StudentMarks {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int total = 0;

        for(int i = 0; i < 5; i++) {
            System.out.print("Enter mark: ");
            int mark = sc.nextInt();

            if(mark < 0 || mark > 100) {
                System.out.println("Invalid mark");
                sc.close();
                return;
            }

            total += mark;
        }

        double average = total / 5.0;
        char grade;

        if(average >= 90)
            grade = 'A';
        else if(average >= 75)
            grade = 'B';
        else if(average >= 50)
            grade = 'C';
        else
            grade = 'F';

        System.out.println("Total: " + total);
        System.out.println("Average: " + average);
        System.out.println("Grade: " + grade);

        sc.close();
    }
}
```

## 7. AI TOOLS USED

1. ChatGPT
2. Google Gemini
3. Claude

## 8. BUG IDENTIFICATION

Some possible errors in the program are:

| Bug | Solution |
|---|---|
| Entering marks above 100 | Add input validation |
| Entering negative marks | Reject negative values |
| Incorrect average calculation | Use floating-point division |
| Incorrect grade calculation | Use proper conditions |

## 9. CODE OPTIMIZATION

1. Use loops to reduce repeated statements.
2. Use arrays or lists to store marks.
3. Use proper conditions to calculate grades.
4. Validate input before calculating the result.
5. Use meaningful variable names.

## 10. TIME COMPLEXITY

The program uses a loop to read five subject marks.

- Time Complexity: O(n)
- Space Complexity: O(n)

Here, n represents the number of subjects.

## 11. UNIT TESTING

| Test Case | Input | Expected Result |
|---|---|---|
| 1 | 90, 85, 80, 95, 90 | Average 88, Grade B |
| 2 | 95, 95, 95, 95, 95 | Average 95, Grade A |
| 3 | 60, 60, 60, 60, 60 | Average 60, Grade C |
| 4 | 30, 40, 35, 45, 40 | Average 38, Grade F |
| 5 | 110, 80, 70, 60, 50 | Invalid mark |

## 12. COMPARISON OF AI TOOLS

| Criteria | ChatGPT | Gemini | Claude |
|---|---|---|---|
| Code Generation | Good | Good | Good |
| Bug Detection | Good | Good | Good |
| Code Explanation | Clear | Clear | Detailed |
| Optimization | Good | Good | Good |
| Unit Testing | Good | Good | Good |

*Note: This is a sample qualitative comparison. Actual tool outputs should be tested before submitting.*

## 13. MANUAL CODING VS AI-ASSISTED CODING

| Manual Coding | AI-Assisted Coding |
|---|---|
| Code is written manually | Code is generated using AI |
| Takes more time | Saves development time |
| Errors are found manually | AI can suggest possible errors |
| Requires programming knowledge | Helps beginners understand code |
| Testing is done manually | AI can generate test cases |

## 14. CODE QUALITY ANALYSIS

The generated programs were compared based on readability, correctness, efficiency and error handling.

AI-assisted programming helps beginners generate code quickly, identify possible bugs and understand programming concepts. However, the generated code must be checked and tested before implementation.

## CONCLUSION

AI-assisted programming helps developers write programs in different programming languages. It also helps identify bugs, optimize code, understand complexity and generate unit tests. Comparing manual coding and AI-assisted coding helps us understand the advantages of using AI in software development.

# Result: The corresponding Prompt is executed successfully.

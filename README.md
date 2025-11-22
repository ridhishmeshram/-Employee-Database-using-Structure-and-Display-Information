    #include <stdio.h>

    struct employee {
    char name[50];
    int emp_id;
    float salary;
    };

    int main() {
    struct employee s[20];  
    int i;
    for (i = 0; i < 5; i++) {
        printf("Enter name of employee %d: ", i + 1);
        scanf("%s", s[i].name);printf("Enter employee ID: ");
        scanf("%d", &s[i].emp_id); 
        printf("Enter salary: ");
        scanf("%f", &s[i].salary); 
    }

    for (i = 0; i < 5; i++) {
        printf("\nEmployee %d:\n", i + 1);
        printf("Name: %s\n", s[i].name);
        printf("Employee ID: %d\n", s[i].emp_id);
        printf("Salary: %.2f\n", s[i].salary);
    }

    return 0;
    }

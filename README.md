# hospital-employee1
c
#include <stdio.h>
struct employee {
    int ID;
    int age;
    int work_experience;
    
};

int main(){
    int ID,age,work_experience;
    struct employee emp1={101,27,2};
    struct employee emp2={102,27,3};
    struct employee emp3={103,23,4};
    

    if(emp1.age==27 && emp1.work_experience>2){
     printf("Employee %d is selected for medical camp\n",emp1.ID);  
    }
    else{
    printf("Employee %d is not selected for medical camp\n",emp1.ID);
}
if(emp2.age==27 && emp2.work_experience>2){
     printf("Employee %d is selected for medical camp\n",emp2.ID);  
    }
    else{
    printf("Employee %d is not selected for medical camp\n",emp2.ID);
}
if(emp3.age==27 && emp3.work_experience>2){
     printf("Employee %d is selected for medical camp\n",emp3.ID);  
    }
    else{
    printf("Employee %d is not selected for medical camp\n",emp3.ID);
}
    return 0;
}

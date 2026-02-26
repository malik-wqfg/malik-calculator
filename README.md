/*
Name:Malik Dryden
Assignment:Homework 1 
Section:007
AI-Usage:No usage
*/

#include <iostream>
using namespace std;

int main()
{
    // Variables (hardcoded values)
    int classes = 28;
    int homework = 88;
    int quizzes = 120;
    int tests = 170;
    int project = 94;
    int finalExam = 85;

    double finalGrade;

    // Calculation
    finalGrade = (classes + homework + quizzes + tests + project + finalExam) / 682.0 * 100;

    // Output
    cout << "Your final grade is: " << finalGrade << "%" << endl;

    return 0;
}

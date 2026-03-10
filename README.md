#include <iostream>
#include <iomanip>
using namespace std;

/*
Name: Malik Dryden
Assignment: Homework 3
Section: 007
AI-Usage: No usage
*/

int main()
{
    int classes, homework, quizzes, tests, project, finalExam;
    double finalGrade;

    cin >> classes;
    cin >> homework;
    cin >> quizzes;
    cin >> tests;
    cin >> project;
    cin >> finalExam;

    finalGrade = (classes + homework + quizzes + tests + project + finalExam) / 682.0 * 100.0;

    cout << fixed << setprecision(3);
    cout << "Your final grade is: " << finalGrade << "%" << endl;

    return 0;
}

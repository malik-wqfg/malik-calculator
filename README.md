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

    cout << "How many classes did you attend? ";
    cin >> classes;           // 32

    cout << "How many total points did you score on homeworks? ";
    cin >> homework;          // 95

    cout << "How many total points did you score on quizzes? ";
    cin >> quizzes;           //135

    cout << "How many total points did you score on tests? ";
    cin >> tests;             // 185

    cout << "How many total points did you score on the final project? ";
    cin >> project;           // 99

    cout << "How many total points did you score on the final exam? ";
    cin >> finalExam;         // 92

    finalGrade = (classes + homework + quizzes + tests + project + finalExam) / 682.0 * 100.0;

    cout << fixed << setprecision(3);
    cout << "Your final grade is: " << finalGrade << "%" << endl;

    return 0;
}

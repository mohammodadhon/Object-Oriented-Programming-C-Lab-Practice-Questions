Question 1 — Student Information Management
Concepts: Encapsulation, private data members, setter/getter functions, and the this keyword.
#include <iostream>
#include <string>
using namespace std;
class Student
{
private:
 int studentId;
 string studentName;
 double cgpa;
public:
 void setStudentId(int studentId)
 {
 this->studentId = studentId;
 }
 void setStudentName(string studentName)
 {
 this->studentName = studentName;
 }
 void setCgpa(double cgpa)
 {
 this->cgpa = cgpa;
 }
 int getStudentId()
 {
 return studentId;
 }
 string getStudentName()
 {
 return studentName;
 }
 double getCgpa()
 {
 return cgpa;
 }
};
int main()
{
 Student s1;
 s1.setStudentId(101);
 s1.setStudentName("Md. Jannatey Adon");
 s1.setCgpa(3.93);
 cout << "Student Information" << endl;
 cout << "Student ID: " << s1.getStudentId() << endl;
 cout << "Student Name: " << s1.getStudentName() << endl;
 cout << "CGPA: " << s1.getCgpa() << endl;
 return 0;
};




 Question 2 — Bank Account Security
Concepts: Encapsulation, data protection, setter/getter functions, and balance validation.
#include <iostream>
#include <string>
using namespace std;
class BankAccount
{
private:
 string accountNumber;
 string accountHolder;
 double balance;
public:
 void setAccountNumber(string accountNumber)
 {
 this->accountNumber = accountNumber;
 }
 void setAccountHolder(string accountHolder)
 {
 this->accountHolder = accountHolder;
 }
 void setBalance(double balance)
 {
 if (balance >= 0)
 {
 this->balance = balance;
 }
 else
 {
 cout << "Invalid Balance!" << endl;
 }
 }
 string getAccountNumber()
 {
 return accountNumber;
 }
 string getAccountHolder()
 {
 return accountHolder;
 }
 double getBalance()
 {
 return balance;
 }
};
int main()
{
 BankAccount b1;
 b1.setAccountNumber("01798619971");
 b1.setAccountHolder("Adhon");
 b1.setBalance(50000);
 cout << "Bank Account Information" << endl;
 cout << "Account Number: " << b1.getAccountNumber() << endl;
 cout << "Account Holder: " << b1.getAccountHolder() << endl;
 cout << "Balance: " << b1.getBalance() << endl;
 return 0;
};






Question 3 — Shape Area Calculator
Concepts: Abstraction, abstract class, pure virtual function, and inheritance.
#include <iostream>
using namespace std;
class Shape
{
protected:
 double dimension;
C++ OOP Lab Practice — Solutions Page 3
public:
 virtual void calculateArea() = 0;
};
class Square : public Shape
{
public:
 Square(double side)
 {
 dimension = side;
 }
 void calculateArea()
 {
 cout << "Area of Square: "
 << dimension * dimension << endl;
 }
};
class Circle : public Shape
{
public:
 Circle(double radius)
 {
 dimension = radius;
 }
 void calculateArea()
 {
 cout << "Area of Circle: "
 << 3.1416 * dimension * dimension << endl;
 }
};
int main()
{
 double side, radius;
 cout << "Enter square side: ";
 cin >> side;
 cout << "Enter circle radius: ";
 cin >> radius;
 Square s1(side);
 Circle c1(radius);
 s1.calculateArea();
 c1.calculateArea();
 return 0;
};






Question 4 — Smartphone Operations
Concepts: Abstraction, pure virtual functions, inheritance, runtime polymorphism, object pointers, new, and delete.
#include <iostream>
using namespace std;
class Smartphone
{
public:
 virtual void takeSelfie() = 0;
 virtual void makeCall() = 0;
 virtual ~Smartphone() {}
};
class Android : public Smartphone
{
public:
 void takeSelfie()
 {
 cout << "Android is taking a selfie." << endl;
 }
 void makeCall()
 {
 cout << "Android is making a call." << endl;
 }
C++ OOP Lab Practice — Solutions Page 4
};
class IPhone : public Smartphone
{
public:
 void takeSelfie()
 {
 cout << "iPhone is taking a selfie." << endl;
 }
 void makeCall()
 {
 cout << "iPhone is making a call." << endl;
 }
};
int main()
{
 Smartphone *ptr;
 ptr = new Android();
 ptr->takeSelfie();
 ptr->makeCall();
 delete ptr;
 ptr = new IPhone();
 ptr->takeSelfie();
 ptr->makeCall();
 delete ptr;
 return 0;
};





Question 5 — Employee Management System (Single Inheritance)
Concepts: Single inheritance, base class, derived class, and code reusability.
#include <iostream>
#include <string>
using namespace std;
class Person
{
public:
 string name;
 int age;
 void displayPersonInfo()
 {
 cout << "Name: " << name << endl;
 cout << "Age: " << age << endl;
 }
};
class Employee : public Person
{
public:
 int employeeId;
 double salary;
 void displayEmployeeInfo()
 {
 displayPersonInfo();
 cout << "Employee ID: " << employeeId << endl;
 cout << "Salary: " << salary << endl;
 }
};
int main()
{
 Employee e1;
 e1.name = "Adhon";
 e1.age = 24;
 e1.employeeId = 101;
 e1.salary = 30000;
 cout << "Employee Information" << endl;
 e1.displayEmployeeInfo();
 return 0;
};






Question 6 — Amphibious Vehicle System (Multiple Inheritance)
Concepts: Multiple inheritance, base classes, and derived class.
#include <iostream>
using namespace std;
class LandVehicle
{
public:
 void landInfo()
 {
 cout << "Vehicle can travel on land." << endl;
 }
};
class WaterVehicle
{
public:
 void waterInfo()
 {
 cout << "Vehicle can travel on water." << endl;
 }
};
class AmphibiousVehicle : public LandVehicle, public WaterVehicle
{
public:
void displayVehicleType()
 {
 cout << "This is an Amphibious Vehicle." << endl;
 }
};
int main()
{
 AmphibiousVehicle v1;
 v1.landInfo();
 v1.waterInfo();
 v1.displayVehicleType();
 return 0;
};





Question 7 — University Academic Structure (Multilevel Inheritance)
Concepts: Multilevel inheritance, base class, and derived class.
#include <iostream>
#include <string>
using namespace std;
class University
{
public:
 void universityInfo()
 {
 cout << "University: BUBT" << endl;
 }
};
class Department : public University
{
public:
 void departmentInfo()
 {
 cout << "Department: CSE" << endl;
 }
};
class Student : public Department
{
public:
 int studentId;
 string studentName;
 void studentInfo()
 {
 cout << "Student ID: " << studentId << endl;
 cout << "Student Name: " << studentName << endl;
 }
};
int main()
{
 Student s1;
 s1.studentId = 101;
 s1.studentName = "Adhon";
 s1.universityInfo();
 s1.departmentInfo();
 s1.studentInfo();
 return 0;
};





Question 8 — Vehicle Information System (Hierarchical Inheritance)
Concepts: Hierarchical inheritance, base class, and multiple derived classes.
#include <iostream>
#include <string>
using namespace std;
class Vehicle
{
public:
void displayVehicleInfo()
 {
 cout << "Vehicle Information" << endl;
 }
};
class Car : public Vehicle
{
public:
 string brand;
 int doors;
 void carInfo()
 {
 cout << "Car Brand: " << brand << endl;
 cout << "Number of Doors: " << doors << endl;
 }
};
class Bus : public Vehicle
{
public:
 int routeNumber;
 int passengerCapacity;
 void busInfo()
 {
 cout << "Route Number: " << routeNumber << endl;
 cout << "Passenger Capacity: " << passengerCapacity << endl;
 }
};
int main()
{
 Car c1;
 Bus b1;
 c1.brand = "Toyota";
 c1.doors = 4;
 b1.routeNumber = 10;
 b1.passengerCapacity = 40;
 cout << "Car Details" << endl;
 c1.displayVehicleInfo();
 c1.carInfo();
 cout << endl;
 cout << "Bus Details" << endl;
 b1.displayVehicleInfo();
 b1.busInfo();
 return 0;
};






Question 9 — Transportation and Fare Management (Hybrid Inheritance)
Concepts: Hybrid inheritance, multiple inheritance, and hierarchical inheritance.
#include <iostream>
using namespace std;
class Vehicle
{
public:
 void vehicleInfo()
 {
 cout << "This is a Vehicle." << endl;
 }
};
class Fare
{
public:
 void fareInfo()
 {
 cout << "Transportation Fare: 100 Taka" << endl;
 }
};
class Car : public Vehicle
{
public:
 void carInfo()
 {
 cout << "This is a Car." << endl;
 }
};
class Bus : public Vehicle, public Fare
{
public:
 void busInfo()
 {
 cout << "This is a Bus." << endl;
 }
};
int main()
{
 Car c1;
 Bus b1;
 cout << "Car Information" << endl;
 c1.vehicleInfo();
 c1.carInfo();
 cout << endl;
 cout << "Bus Information" << endl;
 b1.vehicleInfo();
 b1.fareInfo();
 b1.busInfo();
 return 0;
};




Question 10 — Employee Department System (Encapsulation + Single Inheritance)
Concepts: Encapsulation, setter/getter functions, single inheritance, and private data members.
#include <iostream>
#include <string>
using namespace std;
class Person
{
private:
 string name;
 int age;
public:
 void setName(string name)
 {
 this->name = name;
 }
 void setAge(int age)
 {
 this->age = age;
 }
 string getName()
 {
 return name;
 }
 int getAge()
 {
 return age;
 }
};
class Employee : public Person
{
private:
 int employeeId;
 double salary;
public:
 void setEmployeeId(int employeeId)
 {
 this->employeeId = employeeId;
 }
 void setSalary(double salary)
 {
 this->salary = salary;
 }
 int getEmployeeId()
 {
 return employeeId;
 }
 double getSalary()
 {
 return salary;
 }
};
int main()
{
 Employee e1;
 e1.setName("Adhon");
 e1.setAge(24);
 e1.setEmployeeId(101);
 e1.setSalary(30000);
 cout << "Employee Information" << endl;
 cout << "Name: " << e1.getName() << endl;
 cout << "Age: " << e1.getAge() << endl;
 cout << "Employee ID: " << e1.getEmployeeId() << endl;
 cout << "Salary: " << e1.getSala() << endl;
  return 0;
};






Question 11 — Online Payment System (Abstraction + Inheritance)
Concepts: Abstraction, abstract class, pure virtual function, inheritance, runtime polymorphism, new, and delete.
#include <iostream>
using namespace std;
class Payment
{
public:
 virtual void processPayment() = 0;
 virtual ~Payment() {}
};
class CreditCardPayment : public Payment
{
public:
 void processPayment()
 {
 cout << "Payment processed using Credit Card." << endl;
 }
};
class MobileBankingPayment : public Payment
{
public:
 void processPayment()
 {
 cout << "Payment processed using Mobile Banking." << endl;
 }
};
int main()
{
 Payment *ptr;
 ptr = new CreditCardPayment();
 ptr->processPayment();
 delete ptr;
 ptr = new MobileBankingPayment();
 ptr->processPayment();
 delete ptr;
 return 0;
};






Question 12 — University Course Management System (Complete OOP Practice)
Concepts: Encapsulation, abstraction, inheritance, abstract class, pure virtual function, setter/getter, runtime polymorphism, new,
and delete.
#include <iostream>
#include <string>
using namespace std;
class Course
{
private:
 int courseId;
 string courseName;
public:
 void setCourseId(int courseId)
 {
 this->courseId = courseId;
 }
 void setCourseName(string courseName)
 {
 this->courseName = courseName;
 }
 int getCourseId()
 {
 return courseId;
 }
 string getCourseName()
 {
 return courseName;
 }
 virtual void displayCourseType() = 0;
 virtual ~Course() {}
};
class TheoryCourse : public Course
{
public:
 void displayCourseType()
 {
 cout << "This is a Theory Course." << endl;
 }
};
class LabCourse : public Course
{
public:
 void displayCourseType()
 {
 cout << "This is a Lab Course." << endl;
 }
};
int main()
{
 Course *ptr;
 // Theory Course
 ptr = new TheoryCourse();
 ptr->setCourseId(101);
 ptr->setCourseName("Object Oriented Programming");
 cout << "Theory Course Information" << endl;
 cout << "Course ID: " << ptr->getCourseId() << endl;
 cout << "Course Name: " << ptr->getCourseName() << endl;
 ptr->displayCourseType();
 delete ptr;
 cout << endl;
 // Lab Course
 ptr = new LabCourse();
 ptr->setCourseId(102);
 ptr->setCourseName("OOP Lab");
 cout << "Lab Course Information" << endl;
 cout << "Course ID: " << ptr->getCourseId() << endl;
 cout << "Course Name: " << ptr->getCourseName() << endl;
 ptr->displayCourseType();
 delete ptr;
 return 0;
}

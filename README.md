# practical-1


using System;



namespace StudentAdmission



{
    class Student

    
    {
        // Private Data Members (Access Modifier)
        private int studentId;
        private string studentName;
        private int age;
        private string course;
        private double admissionFee;

        // Constructor
        public Student(int id, string name, int age, string course, double fee)
        {
            studentId = id;
            studentName = name;
            this.age = age;
            this.course = course;
            admissionFee = fee;
        }

        // Public Method
        public void Display()
        {
            Console.WriteLine("\nAdmission Successful!\n");
            Console.WriteLine("========== STUDENT DETAILS ==========");
            Console.WriteLine("Student ID      : " + studentId);
            Console.WriteLine("Student Name    : " + studentName);
            Console.WriteLine("Age             : " + age);
            Console.WriteLine("Course          : " + course);
            Console.WriteLine("Admission Fee   : ₹" + admissionFee);
            Console.WriteLine("=====================================");
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("=====================================");
            Console.WriteLine("   STUDENT ADMISSION MANAGEMENT");
            Console.WriteLine("=====================================");

            Console.Write("Enter Student ID: ");
            int id = Convert.ToInt32(Console.ReadLine());

            Console.Write("Enter Student Name: ");
            string name = Console.ReadLine();

            Console.Write("Enter Age: ");
            int age = Convert.ToInt32(Console.ReadLine());

            Console.Write("Enter Course: ");
            string course = Console.ReadLine();

            Console.Write("Enter Admission Fee: ");
            double fee = Convert.ToDouble(Console.ReadLine());

            // Object Creation
            Student s1 = new Student(id, name, age, course, fee);

            // Method Call
            s1.Display();

            Console.ReadKey();
        }
    }
}

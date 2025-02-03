## Where, Contains, OfType

```Csharp

  internal class Student
  {
      // StudentID = 1, StudentName = "John", Age = 13
      public int StudentID { get; set; }
      public string StudentName { get; set; }
      public int Age { get; set; }


  }

  [TestClass]
  public class LinqExamples
  {

      IList<Student> studentList = null;

      [TestInitialize]
      public void SetupData()
      {
         
          studentList = new List<Student>() {
              new Student() { StudentID = 1, StudentName = "John", Age = 13} ,
              new Student() { StudentID = 2, StudentName = "Moin",  Age = 21 } ,
              new Student() { StudentID = 3, StudentName = "Bill",  Age = 18 } ,
              new Student() { StudentID = 4, StudentName = "Ram" , Age = 20} ,
              new Student() { StudentID = 5, StudentName = "Ron" , Age = 15 }
          };
      }

      [TestMethod]
      public void TestContains()
      {
          // string collection
          IList<string> stringList = new List<string>() {
              "C# Tutorials",
              "VB.NET Tutorials",
              "Learn C++",
              "MVC Tutorials" ,
              "Java"
          };

          // LINQ Query Syntax
          var result = from s in stringList
                       where s.Contains("Tutorials")
                       select s;
          // option 2
          var entity = stringList.Where(rr => rr.Contains("Tutorials"));

          Assert.AreEqual(entity.Count(), result.Count());
      }

      Func<Student, bool> isTeenAger = delegate (Student s) {
          return s.Age > 12 && s.Age < 20;
      };

      [TestMethod]
      public void TestWhereExamples()
      {
          // LINQ Query 1
          var filteredResult = from s in studentList
                               where s.Age > 12 && s.Age < 20
                               select s.StudentName;

          // Option 2 (LINQ Method Syntax)
          var entity = studentList.Where(studentList => studentList.Age > 12 && studentList.Age < 20)
                                  .Select(s => s.StudentName)
                                  .ToList(); // Ensure the result is a List

          // Assert that filteredResult is not null
          Assert.IsNotNull(filteredResult);

          // Convert filteredResult to a List<string> for comparison
          var filteredResultList = filteredResult.ToList();

          // Use CollectionAssert to compare the contents
          CollectionAssert.AreEqual(entity, filteredResultList);

          //option 3
          var filteredResult2 = (from s in studentList
                                                 where isTeenAger(s)
                                                 select s).ToList(); 
          
          Assert.IsNotNull(filteredResult2);

      }

      [TestMethod]
      public void MyTestMethodOfType()
      {
          IList mixedList = new ArrayList
          {
              0,
              "One",
              "Two",
              3,
              new Student() { StudentID = 1, StudentName = "Bill" }
          };

          var stringResult = from s in mixedList.OfType<string>()
                             select s;

          var intResult = from s in mixedList.OfType<int>()
                          select s;
          Assert.IsNotNull(stringResult);
          Assert.IsNotNull(intResult);

          var stringResult2 = mixedList.OfType<string>().ToList();
                             

          var intResult2 = mixedList.OfType<int>();
          Assert.IsNotNull(stringResult2);
          Assert.IsNotNull(intResult2);
      }
```


## Order by
```CSharp
IList<Student> studentList = new List<Student>() { 
    new Student() { StudentID = 1, StudentName = "John", Age = 18 } ,
    new Student() { StudentID = 2, StudentName = "Steve",  Age = 15 } ,
    new Student() { StudentID = 3, StudentName = "Bill",  Age = 25 } ,
    new Student() { StudentID = 4, StudentName = "Ram" , Age = 20 } ,
    new Student() { StudentID = 5, StudentName = "Ron" , Age = 19 } 
};

var orderByResult = from s in studentList
                   orderby s.StudentName 
                   select s;
foreach (var student in studentList)
{
    Console.WriteLine(student.StudentName);
}
var orderByDescendingResult = from s in studentList
                   orderby s.StudentName descending
                   select s;
foreach(var student in orderByDescendingResult)
{
    Console.WriteLine(student.StudentName);
}

var orderByDescendingResult1 = studentList.OrderBy(s=>s.Age);

foreach(var student in orderByDescendingResult1)
{
    Console.WriteLine(student.StudentName);
}
```
## ThenBy
The ThenBy and ThenByDescending extension methods are used for sorting on multiple fields.

The OrderBy() method sorts the collection in ascending order based on specified field. Use ThenBy() method after OrderBy to sort the collection on another field in ascending order. 

The same way, use ThenByDescending method to apply secondary sorting in descending order.

```CSharp

IList<Student> studentList = new List<Student>() {
          new Student() { StudentID = 1, StudentName = "John", Age = 18 } ,
          new Student() { StudentID = 2, StudentName = "Steve",  Age = 15 } ,
          new Student() { StudentID = 3, StudentName = "Bill",  Age = 25 } ,
          new Student() { StudentID = 4, StudentName = "Ram" , Age = 20 } ,
          new Student() { StudentID = 5, StudentName = "Ron" , Age = 19 },
          new Student() { StudentID = 6, StudentName = "Ram" , Age = 18 }
      };

var thenByResult = studentList.OrderBy(s => s.StudentName).ThenBy(s => s.Age);

foreach (var student in thenByResult)
{
    Console.WriteLine( "Student Name {0}, Age {1}",student.StudentName ,student.Age);
}


var thenByDescResult = studentList.OrderBy(s => s.StudentName).ThenByDescending(s => s.Age);

foreach (var student in thenByDescResult)
{
    Console.WriteLine("Student Name {0}, Age {1}", student.StudentName, student.Age);
}

```
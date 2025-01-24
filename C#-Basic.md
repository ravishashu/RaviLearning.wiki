- [OOPS Basic principles](#oops-basic-principles)
  * [Abstraction](#abstraction)
  * [Encapsulation](#encapsulation)
  * [Inheritance](#inheritance)
  * [Polymorphism](#polymorphism)
- [Collections](#collections)
  * [Q. What is IEnumerable in C#?](#q-what-is-ienumerable-in-c--)
  * [Q. What is the difference between IEnumerable and IEnumerator in C#?](#q-what-is-the-difference-between-ienumerable-and-ienumerator-in-c--)
  * [Q. What is the difference between IEnumerable and IQueryable in C#?](#q-what-is-the-difference-between-ienumerable-and-iqueryable-in-c--)

# OOPS Basic principles

* **Abstraction** Modeling the relevant attributes and interactions of entities as classes to define an abstract representation of a system.

* **Encapsulation** Hiding the internal state and functionality of an object and only allowing access through a public set of functions.

* **Inheritance** Ability to create new abstractions based on existing abstractions.

* **Polymorphism** Ability to implement inherited properties or methods in different ways across multiple abstractions.


## Abstraction

Suppose you have three mobile phones as in the following:

Nokia 1400 (Features: Calling, SMS)
Nokia 2700 (Features: Calling, SMS, FM Radio, MP3, Camera)
BlackBerry (Features: Calling, SMS, FM Radio, MP3, Camera, Video Recording, Reading E-mails)
Abstract information (necessary and common information) for the "Mobile Phone" object is that it calls any number and can send an SMS.

So, for a mobile phone object, you will have the abstract class as in the following,  

Suppose you have an object Mobile Phone.

Suppose you have three mobile phones as in the following:

Nokia 1400 (Features: Calling, SMS)
Nokia 2700 (Features: Calling, SMS, FM Radio, MP3, Camera)
BlackBerry (Features: Calling, SMS, FM Radio, MP3, Camera, Video Recording, Reading E-mails)
Abstract information (necessary and common information) for the "Mobile Phone" object is that it calls any number and can send an SMS.

So, for a mobile phone object, you will have the abstract class as in the following,  

```csharp

abstract class MobilePhone {
    public void Calling();
    public void SendSMS();
}
public class Nokia1400: MobilePhone {}
public class Nokia2700: MobilePhone {
    public void FMRadio();
    public void MP3();
    public void Camera();
}
public class BlackBerry: MobilePhone {
    public void FMRadio();
    public void MP3();
    public void Camera();
    public void Recording();
    public void ReadAndSendEmails();
}

```

## Encapsulation
Wrapping up a data member and a method together into a single unit (in other words, class) is called Encapsulation. Encapsulation is like enclosing in a capsule. That is, enclosing the related operations and data related to an object into that object.

Encapsulation is like your bag in which you can keep your pen, book, etcetera. It means this is the property of encapsulating members and functions.


```csharp

class Bag {
    book;
    pen;
    ReadBook();
}

```

## Inheritance
When a class includes a property of another class, it is known as inheritance. Inheritance is a process of object reusability.

For example, a child includes the properties of its parents.


```csharp

public class ParentClass {
    public ParentClass() {
        Console.WriteLine("Parent Constructor.");
    }
    public void print() {
        Console.WriteLine("I'm a Parent Class.");
    }
}
public class ChildClass: ParentClass {
    public ChildClass() {
        Console.WriteLine("Child Constructor.");
    }
    public static void Main() {
        ChildClass child = new ChildClass();
        child.print();
    }
}

```

## Polymorphism
Polymorphism means one name, many forms. One function behaves in different forms. In other words, "Many forms of a single object is called Polymorphism."

Real-world Example of Polymorphism

Example 1

A teacher behaves with his students. 

A teacher behaves with their seniors.

Here the teacher is an object, but the attitude is different in different situations.

Example 2

A person behaves like a son in a house at the same time that the person behaves like an employee in an office.
# Collections

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Collections in C# are a way to group and manage multiple objects together. They are part of the <code inline="">System.Collections</code> and <code inline="">System.Collections.Generic</code> namespaces. Collections can be broadly categorized into <strong>non-generic collections</strong> and <strong>generic collections</strong>.</p>
<h3>1. Non-Generic Collections</h3>
<p>These collections store elements as objects and require type casting when retrieving elements. Examples include <code inline="">ArrayList</code>, <code inline="">Hashtable</code>, and <code inline="">Queue</code>.</p>
<h4>Example of <code inline="">ArrayList</code>:</h4>
<pre><code class="language-csharp">using System;
using System.Collections;

class Program
{
    static void Main()
    {
        ArrayList arrayList = new ArrayList();
        arrayList.Add(10);         // Adding integers
        arrayList.Add("Hello");    // Adding strings
        arrayList.Add(3.14);       // Adding floats

        foreach (var item in arrayList)
        {
            Console.WriteLine(item); // Output: 10, Hello, 3.14
        }
    }
}
</code></pre>
<hr>
<h3>2. Generic Collections</h3>
<p>Generic collections are type-safe, meaning they store only one type of data, which reduces runtime errors. Examples include <code inline="">List&lt;T&gt;</code>, <code inline="">Dictionary&lt;TKey, TValue&gt;</code>, <code inline="">Queue&lt;T&gt;</code>, <code inline="">Stack&lt;T&gt;</code>, and <code inline="">HashSet&lt;T&gt;</code>.</p>
<h4>Example of <code inline="">List&lt;T&gt;</code>:</h4>
<pre><code class="language-csharp">using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        List&lt;int&gt; numbers = new List&lt;int&gt;();
        numbers.Add(10);
        numbers.Add(20);
        numbers.Add(30);

        foreach (int number in numbers)
        {
            Console.WriteLine(number); // Output: 10, 20, 30
        }
    }
}
</code></pre>
<hr>
<h3>Common Collections in C#</h3>
<p>Here’s an overview with examples:</p>

Collection | Description | Example
-- | -- | --
List<T> | A dynamic array that grows automatically as elements are added. | List<int>
Dictionary<TKey, TValue> | A collection of key-value pairs, useful for quick lookups. | Dictionary<int, string>
HashSet<T> | A collection that stores unique elements only. | HashSet<string>
Queue<T> | A First-In-First-Out (FIFO) collection. | Queue<string>
Stack<T> | A Last-In-First-Out (LIFO) collection. | Stack<int>


<hr>
<h3>Example of <code inline="">Dictionary&lt;TKey, TValue&gt;</code>:</h3>
<pre><code class="language-csharp">using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        Dictionary&lt;int, string&gt; students = new Dictionary&lt;int, string&gt;();
        students.Add(1, "John");
        students.Add(2, "Alice");
        students.Add(3, "Bob");

        foreach (var student in students)
        {
            Console.WriteLine($"ID: {student.Key}, Name: {student.Value}");
        }
    }
}
</code></pre>
<hr>
<h3>Example of <code inline="">Queue&lt;T&gt;</code>:</h3>
<pre><code class="language-csharp">using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        Queue&lt;string&gt; queue = new Queue&lt;string&gt;();
        queue.Enqueue("First");
        queue.Enqueue("Second");
        queue.Enqueue("Third");

        while (queue.Count &gt; 0)
        {
            Console.WriteLine(queue.Dequeue()); // Output: First, Second, Third
        }
    }
}
</code></pre>
<hr>
<h3>Example of <code inline="">Stack&lt;T&gt;</code>:</h3>
<pre><code class="language-csharp">using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        Stack&lt;string&gt; stack = new Stack&lt;string&gt;();
        stack.Push("First");
        stack.Push("Second");
        stack.Push("Third");

        while (stack.Count &gt; 0)
        {
            Console.WriteLine(stack.Pop()); // Output: Third, Second, First
        }
    }
}
</code></pre>
<p>Collections are a powerful feature in C#, allowing you to manage data effectively and perform operations like sorting, filtering, and searching. Let me know if you'd like examples of more advanced usage!</p></body></html><!--EndFragment-->
</body>
</html>
## Q. What is IEnumerable in C#?
IEnumerable in C# is an interface that defines one method, GetEnumerator which returns an IEnumerator interface. This allows readonly access to a collection then a collection that implements IEnumerable can be used with a for-each statement.

**Key Points**
* IEnumerable interface contains the System.Collections.Generic namespace.
* IEnumerable interface is a generic interface which allows looping over generic or non-generic lists.
* IEnumerable interface also works with linq query expression.
* IEnumerable interface Returns an enumerator that iterates through the collection.
```csharp

 /// <summary>
 /// IEnumerable when you dont know the input type list can be ArrayList of List
 /// </summary>
 /// <param name="list"></param>
 /// <returns></returns>
 public string LoopingEnumerable(IEnumerable list)
 {
     var result = string.Empty;
     foreach (var item in list)
     {
         result += item;
     }
     return result;
 }

 [Fact]
 public void LoopingEnumerableTest_whenpassedArrayListandList_success()
 {
     var list= new MyIEnumerable().LoopingEnumerable(listList);
     var arr= new MyIEnumerable().LoopingEnumerable(arrayList);
     Assert.Equal(list, arr);
 }
```
## Q. What is the difference between IEnumerable and IEnumerator in C#?

IEnumerable is an interface that defines one method GetEnumerator which returns an IEnumerator interface, this in turn allows readonly access to a collection. A collection that implements IEnumerable can be used with a foreach statement.

```csharp

  /// <summary>
 /// IEnumerator is used by IEnumerable.
 /// </summary>
 /// <param name="list"></param>
 /// <returns></returns>

 public string LoopingEnumerator(IEnumerator list)
 {
     var result = string.Empty;
     while (list.MoveNext())
     {
         result += list.Current;
     }
     return result;
 }

  [Fact]
  public void LoopingEnumeratorTest_whenpassedArrayListandList_success()
  {
      var list = new MyIEnumerable().LoopingEnumerator(listList.AsEnumerable().GetEnumerator());
      var arr = new MyIEnumerable().LoopingEnumerator(arrayList.GetEnumerator());
      Assert.Equal(list, arr);
  }
```

## Q. What is the difference between IEnumerable and IQueryable in CSharp? 

![image](https://github.com/user-attachments/assets/e04a7ef5-ead5-4a0b-8e9d-3caebbf0cf09)

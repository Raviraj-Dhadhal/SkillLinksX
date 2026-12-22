# ASP.NET and C# Viva Preparation
## Question Bank with Short, Viva-Ready Answers

**Scope:** This guide follows only the topics listed in the supplied 2026–27 course curriculum. It focuses on C#, .NET Framework, ASP.NET Web Forms, ADO.NET, and the project/configuration concepts commonly encountered while building the prescribed web application.

**How to prepare tonight**
1. Learn the definitions and differences first.
2. Practise explaining each answer aloud in 2–4 sentences.
3. For coding questions, be ready to write a small example on paper.
4. In the viva, answer the exact question first; add an example only if needed.

---

# PART 1 — Introduction to .NET Technologies

### .NET Framework, architecture, features and application types

**1. What is .NET?**  
.NET is a Microsoft development platform used to build and run different kinds of applications. It provides a runtime, class libraries, language support, and development tools.

**2. What is the .NET Framework?**  
The .NET Framework is Microsoft's Windows-based development and execution platform. It provides the Common Language Runtime (CLR) and the .NET Framework Class Library.

**3. What are the main components of the .NET Framework?**  
The major components are the CLR and the .NET Framework Class Library (FCL). CTS and CLS define type-system and language-interoperability rules.

**4. What is CLR?**  
CLR stands for Common Language Runtime. It executes managed .NET code and provides services such as memory management, garbage collection, exception handling, and security.

**5. What is the .NET Framework Class Library?**  
It is a collection of reusable classes, interfaces, and value types. It provides functionality for strings, collections, file handling, networking, database access, and more.

**6. Explain the basic .NET execution process.**  
A language compiler compiles source code into Intermediate Language (IL) and metadata. The CLR loads the assembly, and the Just-In-Time compiler converts the required IL into native machine code for execution.

**7. What is Intermediate Language (IL/MSIL)?**  
IL, also called MSIL or CIL, is the CPU-independent instruction code produced by a .NET language compiler. It is converted into native code when the application runs.

**8. What is CTS?**  
CTS stands for Common Type System. It defines how types are declared and used in .NET so that types created in different .NET languages can work together.

**9. What is CLS?**  
CLS stands for Common Language Specification. It defines a set of common rules that .NET languages can follow to support language interoperability.

**10. Differentiate CTS and CLS.**  
CTS defines the complete type system supported by .NET. CLS is a subset of rules intended to help different .NET languages interoperate.

**11. What is an assembly?**  
An assembly is a compiled unit of deployment in .NET. It is commonly an `.exe` or `.dll` file and contains IL code, metadata, and an assembly manifest.

**12. What information does an assembly manifest contain?**  
It contains the assembly's identity and information such as its name, version, culture, referenced assemblies, and files.

**13. What is the difference between an EXE and a DLL?**  
An EXE is generally an executable application that can be started. A DLL is a library containing reusable code that can be used by another application.

**14. What is GAC?**  
GAC stands for Global Assembly Cache. In the .NET Framework, it is a machine-wide store for assemblies intended to be shared by multiple applications.

**15. Why is an assembly installed in the GAC?**  
It can be installed in the GAC when multiple applications on the same machine need to share the same assembly. GAC deployment is associated with strong-named assemblies.

**16. What is a strong-named assembly?**  
It is an assembly with a unique identity that includes its name, version, culture, and public key information. A strong name helps distinguish assemblies with the same simple name.

**17. What is reflection in .NET?**  
Reflection is the ability to inspect information about assemblies, classes, methods, properties, and other types at runtime.

**18. Where is reflection useful?**  
It is useful when an application needs to inspect types dynamically, discover members, or invoke methods based on runtime information.

**19. What is JIT compilation?**  
JIT stands for Just-In-Time compilation. It converts IL instructions into native machine code at runtime when the code is required.

**20. Why does .NET use JIT compilation?**  
The compiler can produce IL that is not tied to one processor architecture. JIT compilation converts that IL into machine code suitable for the environment in which the program is running.

**21. What are the JIT types commonly described in .NET Framework textbooks?**  
The commonly described types are normal JIT, Econo JIT, and Pre-JIT. Normal JIT compiles methods when needed; Econo JIT was designed to conserve memory; Pre-JIT compiles code before execution.

**22. What is garbage collection?**  
Garbage collection is the automatic process of reclaiming memory used by managed objects that are no longer reachable by an application.

**23. What are the generations in garbage collection?**  
The managed heap is commonly organised into Generation 0, Generation 1, and Generation 2. New objects generally begin in Generation 0; objects that survive collections may be promoted to older generations.

**24. What is the purpose of Generation 0?**  
It contains newly allocated, usually short-lived objects. It is collected more frequently than older generations.

**25. Can a programmer directly delete a managed object from memory?**  
No. The programmer can stop referencing an object, making it eligible for garbage collection. The CLR decides when to reclaim its memory.

**26. Name the application types that can be developed using .NET.**  
The syllabus covers console applications, desktop applications, web applications, and Web APIs.

**27. What is a console application?**  
It is an application that interacts through a command-line or console window, using input and output such as `Console.ReadLine()` and `Console.WriteLine()`.

**28. What is a desktop application?**  
It is an application that runs on a user's computer and generally provides a graphical user interface.

**29. What is a web application?**  
A web application runs on a web server and is accessed by users through a web browser over HTTP or HTTPS.

**30. What is a Web API?**  
A Web API exposes application functionality through HTTP endpoints so that other applications or clients can request data or services.

---

# PART 2 — C# Language Basics and Console Application Development

### Visual Studio, syntax, data types and program flow

**31. What is C#?**  
C# is a strongly typed, object-oriented programming language used with the .NET platform.

**32. What is an IDE?**  
IDE stands for Integrated Development Environment. It combines tools such as a code editor, build tools, and debugger in one application.

**33. What is Visual Studio?**  
Visual Studio is Microsoft's IDE used to create, edit, build, run, and debug applications, including C# and ASP.NET applications.

**34. What is a project in Visual Studio?**  
A project contains the source files, references, resources, and settings required to build one application or library.

**35. What is a solution in Visual Studio?**  
A solution is a container that can hold and organise one or more related projects.

**36. Differentiate a project and a solution.**  
A project represents one buildable application or library. A solution groups projects that may work together.

**37. What is the `Main()` method?**  
In a traditional C# console application, `Main()` is the entry point from which program execution begins.

**38. Why is `Main()` usually declared static?**  
The runtime must be able to call the entry-point method without first creating an object of its class. A static method can be called through the class.

**39. What is the purpose of `using` in C#?**  
A `using` directive allows types in a namespace to be used without writing their fully qualified names every time.

**40. What is a namespace?**  
A namespace groups related classes and other types and helps prevent naming conflicts.

**41. What is the difference between a namespace and a class?**  
A namespace is a logical grouping of types. A class is a type that defines data and behaviour.

**42. What is a comment? Name its types.**  
A comment is text ignored by the compiler. C# supports single-line comments (`//`), multi-line comments (`/* ... */`), and XML documentation comments (`///`).

**43. How can a C# program be compiled and executed?**  
It can be built and run using Visual Studio. It can also be compiled and executed using the command-line tools supplied with the relevant .NET development environment.

**44. What is a data type?**  
A data type specifies what kind of value a variable can store and what operations can be performed on it.

**45. What are value types?**  
Value types store their value directly as part of the variable's storage. Examples include `int`, `char`, `bool`, and `struct`.

**46. What are reference types?**  
Reference-type variables hold a reference to an object. Examples include classes, arrays, strings, and delegates.

**47. Differentiate value types and reference types.**  
A value-type assignment copies the value. A reference-type assignment copies the reference, so two variables may refer to the same object.

**48. What is a structure in C#?**  
A structure (`struct`) is a value type that can contain fields, properties, methods, and constructors. It is useful for representing small values.

**49. What is CTS in relation to C# data types?**  
CTS provides the common .NET type definitions. C# types such as `int` map to corresponding .NET types such as `System.Int32`.

**50. What is an operator?**  
An operator is a symbol that performs an operation on one or more operands, such as addition, comparison, or logical evaluation.

**51. Name the main categories of operators in C#.**  
Arithmetic, relational, logical, assignment, unary, conditional, and bitwise operators are common categories.

**52. What is the difference between `=` and `==`?**  
`=` assigns a value to a variable. `==` compares two values or references according to the type's equality behaviour.

**53. What is the difference between `&&` and `&`?**  
For Boolean expressions, `&&` is conditional AND and short-circuits when the first operand is false. `&` evaluates both Boolean operands; it can also be used as a bitwise AND operator.

**54. What are decision-making statements?**  
They control which block of code executes based on a condition. Examples include `if`, `if-else`, nested `if`, and `switch`.

**55. What is a `switch` statement?**  
It selects a code branch based on the value of an expression and matching case labels.

**56. What is a loop?**  
A loop repeatedly executes a block of code while a condition or iteration rule allows it.

**57. Differentiate `for` and `while` loops.**  
A `for` loop places initialisation, condition, and iteration expressions together. A `while` loop places only the condition in its header and is useful when the number of iterations is not known in advance.

**58. What is a `do-while` loop?**  
It checks its condition after executing the loop body, so the body runs at least once.

**59. What is the purpose of `break`?**  
`break` immediately terminates the nearest enclosing loop or `switch` statement.

**60. What is the purpose of `continue`?**  
`continue` skips the remaining statements in the current loop iteration and proceeds to the next iteration.

**61. What is an array?**  
An array is a collection of elements of the same type, accessed using an index. In C#, array indexes start at zero.

**62. How do you declare and initialise an array?**  
Example: `int[] marks = { 70, 80, 90 };`. The variable `marks` refers to an array containing three integers.

**63. What is a one-dimensional array?**  
It is a linear sequence of elements accessed with one index, for example `numbers[0]`.

**64. What is a multidimensional array?**  
It is an array with more than one dimension, such as a two-dimensional rectangular array declared as `int[,] matrix`.

**65. What is a jagged array?**  
A jagged array is an array whose elements are themselves arrays. Its inner arrays can have different lengths.

**66. Differentiate a multidimensional array and a jagged array.**  
A rectangular multidimensional array has a fixed size in each dimension. A jagged array contains separate inner arrays that may have different lengths.

### Methods, parameters, classes and objects

**67. What is a method?**  
A method is a named block of code that performs a task and can be called when required.

**68. What are method parameters?**  
Parameters are variables declared in a method signature. They receive values or references supplied by the caller.

**69. What is pass by value?**  
Pass by value gives the method a copy of the argument value. Changes to the parameter itself do not change the caller's variable.

**70. What is pass by reference?**  
Pass by reference allows a method to work with the caller's variable through a reference parameter. Changes to that parameter can change the caller's variable.

**71. What is the `ref` keyword?**  
`ref` passes an argument by reference. The variable must be assigned before it is passed to the method.

**72. What is the `out` keyword?**  
`out` passes an argument by reference for output. The called method must assign a value to the `out` parameter before it returns normally.

**73. Differentiate `ref` and `out`.**  
A `ref` argument must already have a value before the call. An `out` argument need not have a value before the call, but the method must assign it.

**74. What are command-line arguments?**  
They are values supplied when an application is started from the command line. In a traditional entry point, they are received through `string[] args`.

**75. What is a class?**  
A class is a reference type that defines the data and behaviour of objects through members such as fields, properties, and methods.

**76. What is an object?**  
An object is an instance of a class. It has the state and behaviour defined by that class.

**77. Differentiate a class and an object.**  
A class is a blueprint or type definition. An object is an instance created from that class.

**78. What is a field?**  
A field is a variable declared inside a class or structure and is used to store data.

**79. What is a property?**  
A property provides controlled access to data through `get` and/or `set` accessors.

**80. What are access specifiers?**  
Access specifiers control the visibility of types and members. Common C# access levels include `public`, `private`, `protected`, and `internal`.

**81. What is `public`?**  
A public member can be accessed wherever its containing type is accessible.

**82. What is `private`?**  
A private member can be accessed only within the containing type.

**83. What is `protected`?**  
A protected member can be accessed within its containing class and by derived classes, subject to C# access rules.

**84. What is `internal`?**  
An internal type or member is accessible within the same assembly.

**85. What is inheritance?**  
Inheritance allows a derived class to acquire accessible members and behaviour from a base class and extend or customise them.

**86. What is a base class?**  
A base class is the class from which another class derives.

**87. What is a derived class?**  
A derived class is a class that inherits from a base class.

**88. Does C# support multiple inheritance of classes?**  
No. A C# class can inherit from one base class, but it can implement multiple interfaces.

**89. What is method overriding?**  
Method overriding allows a derived class to provide a new implementation of an inherited `virtual` or `abstract` method using `override`.

**90. What is the difference between overloading and overriding?**  
Overloading uses the same method name with different parameter lists, usually in the same type. Overriding replaces an inherited virtual or abstract method implementation in a derived class.

**91. What is a property `get` accessor?**  
The `get` accessor returns the value of a property.

**92. What is a property `set` accessor?**  
The `set` accessor assigns a value to a property. The incoming value is available through the contextual keyword `value`.

**93. What is the `static` keyword?**  
A static member belongs to the type itself rather than to an individual object. It can be accessed using the type name.

**94. What is the `this` keyword?**  
`this` refers to the current instance of a class. It is often used to distinguish instance fields from parameters with the same name.

**95. What is the `base` keyword?**  
`base` is used in a derived class to access members of its base class or call a base-class constructor.

**96. What is the `new` keyword in member declarations?**  
In a member declaration, `new` explicitly hides an inherited member with the same name. The `new` keyword is also used to create objects and arrays.

**97. What is an abstract class?**  
An abstract class cannot be instantiated directly. It can contain abstract members that derived non-abstract classes must implement.

**98. What is a sealed class?**  
A sealed class cannot be used as a base class. It prevents further inheritance from that class.

**99. What is a string in C#?**  
`string` is the C# alias for `System.String`. It represents text and is immutable, meaning its contents cannot be changed after creation.

**100. What does it mean that strings are immutable?**  
It means an operation that appears to modify a string actually creates or returns another string rather than changing the original string object.

**101. Name common string operations.**  
Common operations include `Length`, `ToUpper()`, `ToLower()`, `Trim()`, `Substring()`, `Replace()`, `Contains()`, `IndexOf()`, and `Split()`.

**102. What is the difference between `Equals()` and `==` for strings?**  
For strings, `==` compares string values using string equality semantics. `Equals()` also compares string values; overloads can specify comparison options such as case sensitivity.

---

# PART 3 — Advanced C# Programming

### Interfaces, delegates, events, exceptions, lambda, LINQ and threads

**103. What is an interface?**  
An interface defines a contract that implementing types agree to provide. It can declare members such as methods, properties, events, and indexers.

**104. How does a class implement an interface?**  
The class lists the interface after a colon and provides implementations for the interface members that it is required to implement.

**105. Can a class implement more than one interface?**  
Yes. A class can implement multiple interfaces, even though it can inherit from only one base class.

**106. Differentiate an abstract class and an interface.**  
An abstract class is a base class that can share implementation and state with derived classes. An interface defines a contract; a class can implement multiple interfaces.

**107. What is a delegate?**  
A delegate is a type-safe reference to a method with a compatible signature and return type.

**108. Why are delegates used?**  
Delegates allow methods to be passed as values, enabling callbacks and flexible method invocation.

**109. What are the common types of delegates covered in C#?**  
Common categories are single-cast and multicast delegates. The .NET library also provides generic `Action`, `Func`, and `Predicate` delegate types.

**110. What is a single-cast delegate?**  
A single-cast delegate refers to one method at a time.

**111. What is a multicast delegate?**  
A multicast delegate can refer to more than one method. Invoking it calls its invocation list in order.

**112. What is an event?**  
An event is a mechanism through which a class notifies subscribers that something has happened. Events are based on delegates.

**113. What is the relationship between delegates and events?**  
A delegate defines the method signature used for notification. An event provides a controlled publish-and-subscribe mechanism using a delegate type.

**114. What is an event handler?**  
An event handler is a method that runs in response to an event and has a signature compatible with the event's delegate type.

**115. What is exception handling?**  
Exception handling is the process of detecting and handling runtime errors so that an application can respond appropriately.

**116. What is an exception?**  
An exception is an object that represents an error or unexpected condition during program execution.

**117. Name some common exception types.**  
Examples include `NullReferenceException`, `DivideByZeroException`, `FormatException`, `IndexOutOfRangeException`, and `FileNotFoundException`.

**118. Explain the `try` block.**  
The `try` block contains code that may cause an exception.

**119. Explain the `catch` block.**  
A `catch` block handles an exception thrown from the associated `try` block when its exception type matches.

**120. Explain the `finally` block.**  
The `finally` block is used for cleanup code and normally executes whether or not an exception occurs.

**121. Can one `try` block have multiple `catch` blocks?**  
Yes. Multiple `catch` blocks can handle different exception types. More specific exception types should appear before broader types.

**122. What is a custom exception?**  
A custom exception is an application-defined exception class, generally derived from `Exception`, used to represent a specific application error.

**123. What is the `throw` keyword?**  
`throw` raises an exception. Using `throw;` inside a catch block rethrows the current exception while preserving its original stack information.

**124. What is a lambda expression?**  
A lambda expression is a concise way to write an anonymous function. It is commonly used with delegates and LINQ.

**125. Give the general syntax of a lambda expression.**  
The general form is `(parameters) => expression` or `(parameters) => { statements; }`.

**126. What does the `=>` operator mean?**  
It is the lambda operator. It separates the input parameters on the left from the expression or statement body on the right.

**127. What is LINQ?**  
LINQ stands for Language Integrated Query. It provides a consistent way to query data sources such as in-memory collections.

**128. Why is LINQ useful?**  
It makes filtering, sorting, grouping, and selecting data more readable and expressive than many manual loops.

**129. What is a LINQ query?**  
A LINQ query is an expression that retrieves or transforms data from a supported data source.

**130. Name common LINQ methods.**  
Common methods include `Where()`, `Select()`, `OrderBy()`, `OrderByDescending()`, `FirstOrDefault()`, `Count()`, and `ToList()`.

**131. What does `Where()` do in LINQ?**  
It filters a sequence and returns elements that satisfy a specified condition.

**132. What does `Select()` do in LINQ?**  
It projects each element into a new form, such as selecting one property from each object.

**133. What is multithreading?**  
Multithreading is the ability of a process to execute multiple threads of control. Threads share the process's memory and resources.

**134. What is a thread?**  
A thread is a path of execution within a process.

**135. Why is multithreading used?**  
It can keep work responsive and allow independent tasks to make progress concurrently. It also introduces complexity when threads share data.

**136. How can a thread be created in C#?**  
In the syllabus-level `System.Threading` approach, a `Thread` object can be created with a `ThreadStart` delegate and started using `Start()`.

**137. What does `Start()` do?**  
It requests that the runtime begin execution of the thread's target method on the new thread.

**138. What does `Join()` do?**  
`Join()` makes the calling thread wait until the specified thread has finished.

**139. Name common thread lifecycle states.**  
Commonly discussed states include Unstarted, Running, WaitSleepJoin, and Stopped. Exact state reporting and APIs depend on the .NET version.

**140. What is a race condition?**  
A race condition occurs when the result depends on the unpredictable timing or order of concurrent operations on shared data.

**141. Why is thread safety important?**  
It prevents incorrect results and data corruption when multiple threads access shared data.

---

# PART 4 — Generics and Collections

**142. What are generics?**  
Generics allow classes, interfaces, methods, and delegates to work with a type supplied as a parameter.

**143. What are the advantages of generics?**  
They provide compile-time type safety, reduce explicit casting, and allow reusable code for different data types.

**144. What is a generic class?**  
A generic class declares one or more type parameters, for example `class Box<T>`. The actual type is supplied when the class is used.

**145. What is a collection?**  
A collection is an object that stores and manages a group of elements.

**146. What is `List<T>`?**  
`List<T>` is a generic, resizable collection that stores elements of a specified type and supports index-based access.

**147. What is `Dictionary<TKey, TValue>`?**  
It is a generic collection that stores key-value pairs. Each key must be unique within the dictionary.

**148. What is `Queue<T>`?**  
A queue is a collection that follows FIFO: First In, First Out. Items are generally added at the back and removed from the front.

**149. What is `Stack<T>`?**  
A stack follows LIFO: Last In, First Out. Items are pushed onto and popped from the top.

**150. Differentiate Queue and Stack.**  
A queue removes the oldest inserted item first (FIFO). A stack removes the most recently inserted item first (LIFO).

**151. What is a non-generic collection?**  
A non-generic collection stores elements as `object` rather than enforcing one element type through a generic type parameter.

**152. What is `ArrayList`?**  
`ArrayList` is a non-generic, dynamically sized collection. It can store different object types, but retrieving value types may require casting or unboxing.

**153. What is `Hashtable`?**  
`Hashtable` is a non-generic collection that stores key-value pairs and uses hashing to locate values by key.

**154. Differentiate `List<T>` and `ArrayList`.**  
`List<T>` is generic and provides compile-time type safety. `ArrayList` is non-generic and stores elements as objects, which can require casting.

**155. Differentiate `Dictionary<TKey,TValue>` and `Hashtable`.**  
`Dictionary<TKey,TValue>` is generic and type-safe. `Hashtable` is non-generic and stores keys and values as objects.

**156. How do you add an item to a List?**  
Use `Add()`, for example `names.Add("Amit");`.

**157. How do you remove an item from a List?**  
Use methods such as `Remove(value)`, `RemoveAt(index)`, or `Clear()` depending on what must be removed.

**158. How do you iterate through a collection?**  
A common approach is `foreach`, for example `foreach (int item in numbers) { Console.WriteLine(item); }`.

**159. What is the difference between `Count` and `Capacity` in a List?**  
`Count` is the number of elements currently stored. `Capacity` is the number of elements the internal storage can hold before it needs to grow.

**160. What is boxing?**  
Boxing converts a value type to `object` or to an implemented interface type, wrapping the value in an object representation.

**161. What is unboxing?**  
Unboxing extracts a value type from an object. The cast must be compatible with the actual boxed type.

---

# PART 5 — Web Programming Concepts

**162. What is a web server?**  
A web server receives HTTP requests and returns HTTP responses. It can serve static files and pass dynamic requests to application code.

**163. What is a web browser?**  
A web browser is client software that sends requests to web servers and displays the returned web content.

**164. Explain the client-server model.**  
The browser acts as the client and sends a request. The server processes it and sends a response back to the client.

**165. What is HTTP?**  
HTTP stands for Hypertext Transfer Protocol. It is an application-layer protocol used for communication between clients and servers on the web.

**166. What is an HTTP request?**  
An HTTP request is a message sent by a client to a server. It includes a method, target/resource, headers, and sometimes a body.

**167. What is an HTTP response?**  
An HTTP response is a message sent by the server. It includes a status code, headers, and sometimes a response body.

**168. Name common HTTP methods.**  
Common methods include GET, POST, PUT, PATCH, and DELETE. GET commonly retrieves data, while POST commonly submits data for processing.

**169. What is an HTTP status code?**  
It is a numeric code in the response that indicates the result of the request. For example, 200 means success, 404 means not found, and 500 means an internal server error.

**170. Differentiate GET and POST.**  
GET is commonly used to retrieve a resource and often places parameters in the URL. POST sends data in the request body and is commonly used to submit data.

**171. What is IIS?**  
IIS stands for Internet Information Services. It is Microsoft's web server software for hosting websites and web applications.

**172. What is the role of IIS in an ASP.NET application?**  
IIS receives web requests and hosts or forwards them to the configured ASP.NET application runtime and pipeline.

**173. What is ASP.NET?**  
ASP.NET is Microsoft's web application framework for building dynamic websites and web applications on .NET.

**174. What is ASP.NET Web Forms?**  
ASP.NET Web Forms is a page-based web application model that uses `.aspx` pages, server controls, code-behind files, and an event-driven programming model.

**175. What is the relationship between ASP.NET and the .NET Framework in this course?**  
The curriculum studies ASP.NET with the .NET Framework, including Web Forms and ADO.NET. ASP.NET provides the web application model while the .NET Framework supplies the runtime and libraries.

---

# PART 6 — Designing an ASP.NET Web Application

### ASP.NET page structure and controls

**176. What is an ASP.NET page?**  
An ASP.NET Web Forms page is commonly an `.aspx` file containing markup and server controls. Its server-side logic may be placed in a code-behind file.

**177. What is a code-behind file?**  
A code-behind file contains the server-side C# code associated with an ASP.NET page. It commonly has the `.aspx.cs` extension.

**178. What is the `@ Page` directive?**  
It is a directive at the top of an ASP.NET Web Forms page that specifies page-related settings, such as the language and code-behind class.

**179. What is a server control?**  
A server control is a control processed on the server and commonly declared with `runat="server"`.

**180. What does `runat="server"` mean?**  
It marks an HTML element or ASP.NET control to be processed on the server and made available to server-side code.

**181. What is the page lifecycle?**  
It is the sequence of stages an ASP.NET page goes through while processing a request, including initialisation, loading, event handling, rendering, and unloading.

**182. What is `Page_Load`?**  
`Page_Load` is a page event handler that runs during the page's Load stage. It is commonly used to initialise page data.

**183. What is `IsPostBack`?**  
`IsPostBack` indicates whether the page is being loaded in response to a postback from the client or as a first request.

**184. Why do we check `IsPostBack` in `Page_Load`?**  
It is commonly checked to perform initial data binding or setup only on the first page request, avoiding unnecessary reinitialisation on postbacks.

**185. What is postback?**  
A postback occurs when a page submits data back to the same server page for processing.

**186. What is AutoPostBack?**  
`AutoPostBack` is a property on supported server controls. When enabled, changing the control's value can automatically submit the page to the server.

**187. What is the difference between a normal HTML control and an HTML server control?**  
A normal HTML control is processed by the browser. An HTML server control is marked with `runat="server"` so server-side code can access it.

**188. What are standard controls?**  
Standard controls are common ASP.NET Web Forms controls such as Label, TextBox, Button, CheckBox, RadioButton, and HyperLink.

**189. What is a Label control?**  
A Label control displays text on an ASP.NET page.

**190. What is a TextBox control?**  
A TextBox control accepts text input from the user. Its `Text` property is commonly used to read or set its value.

**191. What is a Button control?**  
A Button control submits the page and can raise a server-side Click event.

**192. What is a DropDownList control?**  
It displays a list of options from which a user can select one item.

**193. What is a CheckBox control?**  
It represents an option that can be checked or unchecked.

**194. What is a RadioButton control?**  
It represents an option in a group where the user generally selects one option from the group.

**195. What are navigation controls?**  
They help users navigate through a website. Examples in ASP.NET Web Forms include Menu, TreeView, and SiteMapPath.

**196. What are rich controls?**  
Rich controls provide more advanced user-interface functionality than basic controls. Examples commonly taught in Web Forms include Calendar and AdRotator.

**197. What are Login controls?**  
They are ASP.NET Web Forms controls that support common authentication-related user-interface tasks, such as login and password recovery.

**198. Name some ASP.NET Login controls.**  
Examples include Login, LoginView, LoginStatus, LoginName, CreateUserWizard, and PasswordRecovery.

**199. What are validation controls?**  
Validation controls check user input on the server and can also provide client-side validation where supported.

**200. Name the ASP.NET validation controls.**  
RequiredFieldValidator, RangeValidator, CompareValidator, RegularExpressionValidator, CustomValidator, and ValidationSummary.

**201. What is RequiredFieldValidator?**  
It checks that the user has supplied a value in the associated input control.

**202. What is RangeValidator?**  
It checks whether a value falls within a specified minimum and maximum range.

**203. What is CompareValidator?**  
It compares an input value with another control, a constant value, or a specified data type.

**204. What is RegularExpressionValidator?**  
It checks whether an input value matches a specified regular-expression pattern.

**205. What is CustomValidator?**  
It allows application-specific validation logic to be implemented by the developer.

**206. What is ValidationSummary?**  
It displays a summary of validation error messages from validation controls on a page.

**207. What is a validation group?**  
A validation group allows a set of validation controls and a button to validate a particular group of inputs independently of other groups on the page.

**208. What is a Web User Control?**  
A Web User Control is a reusable piece of an ASP.NET Web Forms page, usually stored in an `.ascx` file.

**209. Why are user controls used?**  
They allow repeated UI sections and related behaviour to be created once and reused across multiple pages.

**210. What is a Master Page?**  
A Master Page defines a common layout for multiple ASP.NET Web Forms pages, such as a shared header, navigation area, and footer.

**211. What is a ContentPlaceHolder?**  
It is a region in a Master Page where a content page can supply its page-specific content.

**212. What is a content page?**  
A content page uses a Master Page and provides content for its ContentPlaceHolder regions.

**213. Differentiate a Master Page and a User Control.**  
A Master Page defines the shared overall layout of pages. A User Control is a reusable component that can be placed inside a page or another suitable control.

**214. What is a theme in ASP.NET?**  
A theme is a collection of visual resources, such as skins and style-related resources, used to maintain a consistent appearance across pages.

**215. What is a skin file?**  
A skin file defines appearance-related property settings for ASP.NET server controls within a theme.

**216. How do you run an ASP.NET Web Forms application?**  
Open the solution in Visual Studio, set the appropriate web project as the startup project, build it, and run it using the configured development server or IIS.

---

# PART 7 — Data Access Using ADO.NET

### Architecture, connected/disconnected models and CRUD

**217. What is ADO.NET?**  
ADO.NET is the .NET data-access technology used to connect to data sources, execute commands, and retrieve or modify data.

**218. What is the role of ADO.NET?**  
It provides classes for connecting to a database, executing SQL commands, reading results, and working with data in connected or disconnected form.

**219. What are the main parts of ADO.NET architecture?**  
ADO.NET includes .NET data providers and disconnected data classes such as DataSet. A provider commonly supplies Connection, Command, DataReader, and DataAdapter objects.

**220. What is a data provider?**  
A data provider is a set of classes that allows an application to communicate with a particular type of data source.

**221. Name the main ADO.NET objects.**  
Connection, Command, DataReader, DataAdapter, DataSet, DataTable, DataColumn, DataRow, DataRelation, and DataView.

**222. What is the Connection object?**  
It establishes a connection between the application and a data source.

**223. What is a connection string?**  
A connection string contains information needed to connect to a data source, such as the server, database, authentication details, and provider-specific options.

**224. Why should a connection string be stored in configuration?**  
It separates connection settings from application code and makes it easier to manage settings for different environments.

**225. What is the Command object?**  
A Command object represents a SQL statement or stored procedure to execute against a data source using a connection.

**226. What is `ExecuteNonQuery()`?**  
It executes a command that does not return a result set, commonly INSERT, UPDATE, or DELETE. It returns the number of affected rows when supported by the provider.

**227. What is `ExecuteScalar()`?**  
It executes a command and returns the first column of the first row of the result set, commonly used for a single value such as a count.

**228. What is `ExecuteReader()`?**  
It executes a command and returns a DataReader for reading rows from the result.

**229. What is a DataReader?**  
A DataReader provides fast, forward-only, read-only access to query results while the connection remains open.

**230. What does forward-only mean in DataReader?**  
It means the reader moves from the current row to the next row and does not move backwards to previously read rows.

**231. What does read-only mean in DataReader?**  
It means the reader is used to retrieve data and not to edit the returned rows directly.

**232. What is a DataAdapter?**  
A DataAdapter acts as a bridge between a data source and a disconnected DataSet or DataTable. It can fill data and apply updates through configured commands.

**233. What is a DataSet?**  
A DataSet is an in-memory, disconnected representation of data. It can contain multiple DataTables and relationships between them.

**234. What is a DataTable?**  
A DataTable represents an in-memory table containing rows and columns.

**235. What is a DataColumn?**  
A DataColumn represents a column in a DataTable and defines information such as its name and data type.

**236. What is a DataRow?**  
A DataRow represents one record or row in a DataTable.

**237. What is a DataRelation?**  
A DataRelation defines a relationship between tables in a DataSet, commonly based on related parent and child columns.

**238. What is a DataView?**  
A DataView provides a customised view of the rows in a DataTable, including sorting and filtering, without changing the underlying table.

**239. Differentiate connected and disconnected architecture.**  
In the connected model, the application generally keeps the database connection open while reading through a DataReader. In the disconnected model, data is fetched into a DataSet or DataTable and can be worked with after the connection is closed.

**240. Differentiate DataReader and DataSet.**  
DataReader is connected, forward-only, and read-only. DataSet is disconnected, in-memory, and can hold multiple related tables.

**241. Differentiate DataAdapter and DataReader.**  
DataReader reads rows directly while the connection is open. DataAdapter fills or updates disconnected data structures such as DataSet and DataTable.

**242. What is CRUD?**  
CRUD stands for Create, Read, Update, and Delete. These are the four basic operations performed on stored data.

**243. Which SQL statements are used for CRUD?**  
INSERT is used to create records, SELECT to read records, UPDATE to modify records, and DELETE to remove records.

**244. How is an INSERT operation performed using ADO.NET?**  
Create a connection and command, use an INSERT statement with parameters, open the connection, and execute the command using `ExecuteNonQuery()`.

**245. How is a SELECT operation performed using ADO.NET?**  
Create a connection and command with a SELECT statement, open the connection, call `ExecuteReader()` or use a DataAdapter, and process the returned data.

**246. How is an UPDATE operation performed using ADO.NET?**  
Create a parameterised UPDATE command, open the connection, and execute it using `ExecuteNonQuery()`.

**247. How is a DELETE operation performed using ADO.NET?**  
Create a parameterised DELETE command, open the connection, and execute it using `ExecuteNonQuery()`.

**248. Why should SQL parameters be used?**  
Parameters help treat user input as data rather than SQL code, reducing SQL injection risk. They also handle values and data types more reliably.

**249. What is SQL injection?**  
SQL injection is an attack in which malicious input changes the meaning of a dynamically constructed SQL statement.

**250. Why should a database connection be closed?**  
Closing or disposing a connection releases database resources and returns the connection to the connection pool when pooling is enabled.

**251. What is connection pooling?**  
Connection pooling reuses previously opened physical database connections to reduce the overhead of repeatedly creating new connections.

**252. What is the purpose of `using` with a connection?**  
A `using` statement ensures that an object such as a database connection is disposed when the scope ends, including when an exception occurs.

**253. What is a parameterised query?**  
It is a query that uses named or positional parameters instead of concatenating user-provided values directly into SQL text.

**254. What is the difference between `DataTable` and `DataSet`?**  
A DataTable represents one in-memory table. A DataSet can contain multiple DataTables and relations between them.

---

# PART 8 — State Management

**255. What is state management?**  
State management is the process of preserving information across multiple HTTP requests because HTTP itself is stateless.

**256. Why is state management required in web applications?**  
A web server does not automatically remember all page data between separate requests. State management preserves information such as user choices or login-related state.

**257. What are the two main categories of ASP.NET state management?**  
Client-side state management and server-side state management.

**258. What is client-side state management?**  
The state is stored on or sent by the client, such as through ViewState, cookies, hidden fields, or query strings.

**259. What is server-side state management?**  
The state is stored on the server, such as in Session state or Application state.

**260. What is ViewState?**  
ViewState preserves page and control values between postbacks on the same ASP.NET Web Forms page. It is stored in a hidden field in the page.

**261. What is a hidden field?**  
A hidden field is an HTML form field that is not visibly displayed but can submit a value to the server with the form.

**262. What is a cookie?**  
A cookie is a small piece of data stored by the browser and sent with matching requests to the website.

**263. What is a query string?**  
A query string is the part of a URL after `?` that carries key-value parameters, for example `Details.aspx?id=10`.

**264. What is Session state?**  
Session state stores user-specific information on the server across requests during a user's session.

**265. What is Application state?**  
Application state stores data shared by users of an ASP.NET application within the application's lifetime.

**266. Differentiate Session and Application state.**  
Session state is associated with an individual user's session. Application state is shared across users of the application.

**267. Differentiate ViewState and Session state.**  
ViewState is page-specific and is carried in the page response/request. Session state is stored on the server and is associated with a user's session.

**268. Differentiate cookies and Session state.**  
Cookies are stored by the browser and sent with requests. Session data is stored on the server, while the browser commonly holds a session identifier in a cookie.

**269. What is the limitation of query strings?**  
Values are visible in the URL, can be modified by the user, and should not be used for sensitive information.

**270. What is the limitation of ViewState?**  
It can increase page size because its data is sent to and from the browser with postbacks. It should not be used for sensitive information merely because it is encoded.

---

# PART 9 — Project, Visual Studio and ASP.NET File Concepts
## Asked at the end: know the purpose of each file

**271. What is a `.sln` file?**  
A `.sln` file is a Visual Studio solution file. It records the projects and solution-level organisation and configuration.

**272. What is a `.csproj` file?**  
A `.csproj` file is a C# project file. It contains project settings, references, build configuration, and information about source files and resources, depending on the project format.

**273. What is the difference between `.sln` and `.csproj`?**  
The `.sln` file organises one or more projects. The `.csproj` file defines an individual C# project and how it is built.

**274. What is `Web.config`?**  
`Web.config` is an XML configuration file used by ASP.NET applications on the .NET Framework. It can store application settings, connection strings, authentication settings, compilation settings, and other web-application configuration.

**275. Why is `Web.config` important?**  
It keeps configuration separate from application code and allows ASP.NET and IIS-related application settings to be specified centrally.

**276. What is the difference between `App.config` and `Web.config`?**  
In traditional .NET Framework applications, `App.config` is commonly used by desktop and console applications, while `Web.config` is used by ASP.NET web applications.

**277. What is an `.aspx` file?**  
An `.aspx` file is an ASP.NET Web Forms page. It contains page markup and server-control declarations.

**278. What is an `.aspx.cs` file?**  
It is the C# code-behind file associated with an ASP.NET Web Forms page. It contains event handlers and server-side page logic.

**279. What is an `.aspx.designer.cs` file?**  
It is a generated code file that declares the page's server-control fields so that the code-behind file can access those controls.

**280. What is an `.ascx` file?**  
It defines an ASP.NET Web Forms User Control, a reusable UI component.

**281. What is a `.master` file?**  
It defines an ASP.NET Master Page, which provides a common layout for content pages.

**282. What is the `Bin` folder?**  
In a traditional ASP.NET application, the `Bin` folder commonly contains compiled application assemblies and referenced DLL files used by the web application.

**283. What is the `App_Code` folder?**  
In ASP.NET Web Site projects, `App_Code` is a special folder for source code that ASP.NET compiles and makes available to the application. Its role depends on the project model.

**284. What is the `App_Data` folder?**  
It is a special ASP.NET folder commonly used to store application data files, such as local database files, that are not intended to be served directly as normal web content.

**285. What is the `Scripts` folder?**  
It commonly contains client-side script files such as JavaScript libraries or application scripts.

**286. What is the `Content` folder?**  
It commonly contains static content such as CSS files, images, and other design resources. The exact folder structure depends on the project template.

**287. What is a reference in a project?**  
A reference allows a project to use types and functionality from another assembly or project.

**288. What is NuGet?**  
NuGet is the package-management system commonly used in .NET projects to add and manage external libraries and their dependencies.

**289. What is Build in Visual Studio?**  
Build compiles the project and produces its output, reporting compilation errors and warnings.

**290. What is Rebuild?**  
Rebuild cleans the previous build output and then builds the project again.

**291. What is Clean?**  
Clean removes generated build output so that the project can be built again from a clean state.

**292. What is debugging?**  
Debugging is the process of finding and fixing errors by running the application under a debugger, setting breakpoints, and inspecting variables and program flow.

**293. What is a breakpoint?**  
A breakpoint pauses program execution at a selected line so the developer can inspect the application's state.

**294. What is the difference between a compile-time error and a runtime error?**  
A compile-time error is detected while the code is being compiled, such as a syntax or type error. A runtime error occurs while the application is executing.

**295. What is a namespace import in a code-behind file?**  
A `using` directive imports a namespace so that its types can be referenced without writing their full namespace-qualified names.

**296. What is the purpose of the `ConnectionStrings` section in `Web.config`?**  
It stores named database connection strings so application code can retrieve the appropriate connection configuration by name.

**297. What is the `appSettings` section in `Web.config`?**  
It stores simple key-value application settings that can be read by application code.

**298. What is the difference between authentication and authorization?**  
Authentication verifies who a user is. Authorization determines what an authenticated or identified user is allowed to access.

**299. Why should passwords and secrets not be written directly in source code?**  
Hard-coded secrets can be exposed through source files or version control. Sensitive configuration should be protected and managed appropriately for the deployment environment.

**300. If your ASP.NET page is not opening, what would you check first?**  
Check the startup project and start page, build errors, page and code-behind references, `Web.config`, IIS or development-server configuration, and the error message shown by the browser or Visual Studio.

---

# PART 10 — Quick Difference Questions

| Pair | Main difference |
|---|---|
| CLR vs FCL | CLR executes and manages code; FCL provides reusable classes and APIs. |
| CTS vs CLS | CTS defines the .NET type system; CLS defines common language interoperability rules. |
| Value type vs reference type | Value assignment copies the value; reference assignment copies the reference. |
| `ref` vs `out` | `ref` requires an initialised argument; `out` must be assigned by the called method. |
| Class vs object | Class is a type definition; object is an instance. |
| Overloading vs overriding | Overloading changes the parameter list; overriding replaces inherited virtual behaviour. |
| Abstract vs sealed class | Abstract classes cannot be instantiated directly; sealed classes cannot be inherited. |
| Interface vs abstract class | A class can implement multiple interfaces but inherit from only one class. |
| Delegate vs event | A delegate references compatible methods; an event exposes a controlled notification mechanism. |
| `throw` vs `throw ex` | `throw;` preserves the original stack trace when rethrowing in a catch block; `throw ex;` resets the throw location. |
| `for` vs `while` | `for` groups loop control expressions; `while` uses a condition and is useful for an unknown iteration count. |
| Array vs List | An array has a fixed length after creation; `List<T>` can grow or shrink. |
| Queue vs Stack | Queue is FIFO; Stack is LIFO. |
| Generic vs non-generic collection | Generic collections provide type safety; non-generic collections store values as objects. |
| GET vs POST | GET commonly retrieves; POST commonly submits data for processing. |
| Browser vs web server | Browser sends requests and displays responses; web server processes requests and returns responses. |
| HTML control vs server control | A normal HTML control is browser-side; a server control is processed by ASP.NET. |
| Postback vs first request | A first request loads the page initially; a postback submits the page back to the server. |
| Master Page vs User Control | Master Page defines shared page layout; User Control is a reusable component. |
| DataReader vs DataSet | DataReader is connected and forward-only; DataSet is disconnected and can contain multiple tables. |
| DataAdapter vs DataReader | DataAdapter transfers data between a source and a DataSet/DataTable; DataReader streams query results. |
| DataTable vs DataSet | DataTable is one table; DataSet can contain multiple tables and relations. |
| Connected vs disconnected | Connected access keeps a connection open while reading; disconnected access works with a local in-memory copy. |
| Session vs Application | Session is per user; Application state is shared by the application. |
| ViewState vs QueryString | ViewState travels in a page hidden field; query-string values appear in the URL. |
| `.sln` vs `.csproj` | Solution groups projects; project defines one project's build and source configuration. |
| `.aspx` vs `.aspx.cs` | `.aspx` contains page markup; `.aspx.cs` contains server-side C# code-behind. |

---

# PART 11 — Small Code Patterns to Be Able to Explain

### 1. Console input and output

```csharp
using System;

class Program
{
    static void Main()
    {
        Console.Write("Enter your name: ");
        string name = Console.ReadLine();
        Console.WriteLine("Hello " + name);
    }
}
```

**Explain:** `Main()` is the entry point. `Write()` displays a prompt, `ReadLine()` accepts input, and `WriteLine()` displays output.

### 2. `ref` and `out`

```csharp
static void Increase(ref int number)
{
    number++;
}

static void GetValue(out int number)
{
    number = 100;
}
```

**Explain:** `ref` allows the method to change an already initialised caller variable. `out` requires the method to assign a value before returning.

### 3. Class, object and property

```csharp
class Student
{
    public string Name { get; set; }
}

Student s = new Student();
s.Name = "Asha";
Console.WriteLine(s.Name);
```

**Explain:** `Student` is the class, `s` is an object, and `Name` is a property with get and set accessors.

### 4. Inheritance and overriding

```csharp
class Animal
{
    public virtual void Sound()
    {
        Console.WriteLine("Animal sound");
    }
}

class Dog : Animal
{
    public override void Sound()
    {
        Console.WriteLine("Bark");
    }
}
```

**Explain:** `Dog` inherits from `Animal` and overrides its virtual `Sound()` method.

### 5. Interface implementation

```csharp
interface IPrintable
{
    void Print();
}

class Report : IPrintable
{
    public void Print()
    {
        Console.WriteLine("Printing report");
    }
}
```

**Explain:** `Report` implements the contract declared by `IPrintable`.

### 6. Exception handling

```csharp
try
{
    int a = 10;
    int b = 0;
    Console.WriteLine(a / b);
}
catch (DivideByZeroException)
{
    Console.WriteLine("Cannot divide by zero");
}
finally
{
    Console.WriteLine("Finished");
}
```

**Explain:** The `try` block contains risky code, `catch` handles the matching exception, and `finally` performs cleanup or final actions.

### 7. Lambda and LINQ

```csharp
int[] numbers = { 1, 2, 3, 4, 5 };
var evenNumbers = numbers.Where(n => n % 2 == 0);
```

**Explain:** `Where()` filters the sequence. `n => n % 2 == 0` is a lambda expression that selects even numbers. This example needs `using System.Linq;`.

### 8. Generic collection

```csharp
List<string> names = new List<string>();
names.Add("Asha");
names.Add("Ravi");

foreach (string name in names)
{
    Console.WriteLine(name);
}
```

**Explain:** `List<string>` stores strings, `Add()` inserts elements, and `foreach` iterates over them. This example needs `using System.Collections.Generic;`.

### 9. ADO.NET connected read — provider-neutral pattern

```csharp
using (SqlConnection con = new SqlConnection(connectionString))
using (SqlCommand cmd = new SqlCommand(
    "SELECT Name FROM Students WHERE Id = @Id", con))
{
    cmd.Parameters.AddWithValue("@Id", 1);
    con.Open();

    using (SqlDataReader reader = cmd.ExecuteReader())
    {
        while (reader.Read())
        {
            Console.WriteLine(reader["Name"]);
        }
    }
}
```

**Explain:** The connection opens, the parameterised command executes, and the DataReader reads rows while the connection remains open. This sample uses SQL Server classes, so it requires the appropriate SQL client namespace/package for the project's .NET version.

### 10. ADO.NET insert pattern

```csharp
string query = "INSERT INTO Students(Name) VALUES(@Name)";

using (SqlConnection con = new SqlConnection(connectionString))
using (SqlCommand cmd = new SqlCommand(query, con))
{
    cmd.Parameters.AddWithValue("@Name", "Asha");
    con.Open();
    int rows = cmd.ExecuteNonQuery();
}
```

**Explain:** A parameterised INSERT is executed with `ExecuteNonQuery()`. The returned value indicates the number of affected rows when supported by the provider.

---

# PART 12 — Final Viva Checklist

Before the viva, make sure you can explain these without looking:

- [ ] CLR, FCL, CTS, CLS, IL, assembly, GAC, reflection, JIT and garbage collection.
- [ ] Project vs solution, `Main()`, namespace, `using`, data types, arrays and operators.
- [ ] Pass by value, `ref`, `out`, classes, objects, access specifiers and inheritance.
- [ ] `static`, `this`, `base`, `new`, `abstract`, `sealed`, properties and string operations.
- [ ] Interfaces, delegates, events, exception handling, lambda expressions and LINQ.
- [ ] Threads, generics, List, Dictionary, Queue, Stack, ArrayList and Hashtable.
- [ ] HTTP request/response, IIS, ASP.NET page structure, postback and AutoPostBack.
- [ ] Standard, HTML, navigation, rich, login and validation controls.
- [ ] User Controls, Master Pages and themes.
- [ ] ADO.NET architecture, connected/disconnected models and all listed ADO.NET objects.
- [ ] CRUD operations and the purpose of SQL parameters.
- [ ] Client-side and server-side state management techniques.
- [ ] `.sln`, `.csproj`, `Web.config`, `.aspx`, code-behind, designer file, `Bin`, `App_Code`, and `App_Data`.

**Important exam note:** This question bank is intentionally limited to the topics in the curriculum you supplied. Some implementation details can vary by Visual Studio, .NET Framework, and ASP.NET project version. If your lab used a specific version, describe the behaviour you actually used in that lab.

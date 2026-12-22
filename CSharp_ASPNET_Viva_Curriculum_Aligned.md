# C# and ASP.NET Web Application Viva Question Bank
## Curriculum-aligned preparation | 2026–27

**Coverage:** This question bank follows the eight units in the syllabus supplied by the student. It focuses on .NET Framework, C#, ASP.NET Web Forms, ADO.NET, and state management. Project-file questions are kept in the final part, as requested.

**Answering strategy:** Give the definition first, explain its purpose, and then give a small example or difference if the examiner asks for more detail.

---

# UNIT 1 — Introduction to .NET Technologies

## .NET Framework, architecture, features and versions

**1. What is .NET?**  
.NET is Microsoft's development platform for building and running applications. It provides a runtime, class libraries, language support, and development tools.

**2. What is the .NET Framework?**  
The .NET Framework is Microsoft's Windows-based platform for developing and running applications. It includes the Common Language Runtime (CLR) and the .NET Framework Class Library.

**3. What are the main components of the .NET Framework?**  
The key components are the CLR and the .NET Framework Class Library (FCL). The Common Type System (CTS) and Common Language Specification (CLS) support consistent types and language interoperability.

**4. Explain the architecture of the .NET Framework.**  
A .NET language compiler converts source code into Intermediate Language (IL) and metadata. The CLR loads the assembly, JIT-compiles IL into native machine code, and manages execution. The class library supplies reusable functionality.

**5. What is CLR?**  
CLR stands for Common Language Runtime. It is the execution environment for managed .NET code and provides services such as memory management, garbage collection, exception handling, and security.

**6. What is the .NET Framework Class Library?**  
It is a collection of reusable classes, interfaces, and value types. It provides common functionality such as string handling, collections, file access, networking, and database access.

**7. What is managed code?**  
Managed code is code that executes under the control of the CLR and benefits from runtime services such as garbage collection and exception handling.

**8. What is unmanaged code?**  
Unmanaged code executes outside the CLR's management. Native code written in languages such as C or C++ is a common example.

**9. What is Intermediate Language (IL/MSIL)?**  
IL, also called MSIL or CIL, is the CPU-independent instruction code produced by a .NET language compiler. The runtime converts it into native machine code.

**10. What is CTS?**  
CTS stands for Common Type System. It defines how types are declared and used in .NET so that different .NET languages can share and understand types.

**11. What is CLS?**  
CLS stands for Common Language Specification. It is a set of common rules that .NET languages can follow to support interoperability.

**12. Differentiate CTS and CLS.**  
CTS defines the .NET type system. CLS defines a common subset of rules that languages can follow to interoperate.

**13. What is an assembly?**  
An assembly is a compiled unit of deployment in .NET, commonly an `.exe` or `.dll`. It contains IL code, metadata, and an assembly manifest.

**14. What is an assembly manifest?**  
The manifest contains the assembly's identity and information such as its name, version, culture, referenced assemblies, and files.

**15. What are the important features of the .NET Framework?**  
Important features include language interoperability, a managed execution environment, automatic memory management, a common class library, exception handling, and support for different application types.

**16. What is meant by language interoperability?**  
It means code written in different .NET languages can work together because they use the common runtime and type system, subject to language compatibility rules.

**17. Name the versions of the .NET Framework.**  
Important .NET Framework releases include 1.0, 1.1, 2.0, 3.0, 3.5, 4.0, 4.5, 4.5.1, 4.5.2, 4.6, 4.6.1, 4.6.2, 4.7, 4.7.1, 4.7.2, and 4.8/4.8.1. The version available depends on the Windows and development environment.

**18. What is the difference between .NET Framework and modern .NET?**  
The .NET Framework is the older Windows-focused implementation used by many traditional applications, including Web Forms. Modern .NET is the newer, cross-platform implementation. For this syllabus, ASP.NET Web Forms and the classic project files generally refer to .NET Framework.

## Application development using .NET

**19. What is a console application?**  
A console application runs in a command-line window and commonly accepts input and displays output using `Console.ReadLine()` and `Console.WriteLine()`.

**20. What is a desktop application?**  
A desktop application runs on a user's computer and commonly provides a graphical user interface.

**21. What is a web application?**  
A web application runs on a web server and is accessed through a browser using HTTP or HTTPS.

**22. What is a Web API?**  
A Web API exposes application functionality through HTTP endpoints so that other applications can request data or services.

**23. Differentiate console, desktop and web applications.**  
A console application uses command-line input/output. A desktop application runs locally with a graphical interface. A web application is hosted on a server and accessed through a browser.

## GAC, reflection, JIT and garbage collection

**24. What is GAC?**  
GAC stands for Global Assembly Cache. It is a machine-wide store for shared .NET Framework assemblies.

**25. Why is GAC used?**  
It allows multiple applications on the same computer to share an assembly installed centrally, rather than each application maintaining a separate copy.

**26. What is a strong-named assembly?**  
It has a unique identity that includes its name, version, culture, and public-key information. Strong names are used for assemblies installed in the GAC.

**27. What is reflection?**  
Reflection allows a program to inspect information about assemblies, types, methods, properties, and other members at runtime.

**28. Give uses of reflection.**  
Reflection can be used to inspect a type's members, discover metadata, and invoke members dynamically when the type is known only at runtime.

**29. What is JIT compilation?**  
JIT stands for Just-In-Time compilation. It converts IL instructions into native machine code at runtime when the code is required.

**30. Why is JIT compilation required?**  
The .NET compiler produces IL that is independent of a particular processor. JIT converts that IL into machine code suitable for the system running the application.

**31. What are the types of JIT compilation commonly described in .NET Framework?**  
The traditional textbook categories are Normal JIT, Econo JIT, and Pre-JIT. Normal JIT compiles methods when required; Econo JIT was designed to reduce memory use; Pre-JIT compiles code before execution.

**32. What is garbage collection?**  
Garbage collection is the automatic process of reclaiming memory occupied by managed objects that are no longer reachable by the application.

**33. What are the generations in garbage collection?**  
The managed heap is commonly divided into Generation 0, Generation 1, and Generation 2. New objects generally start in Generation 0; objects that survive collections can be promoted.

**34. What is the purpose of Generation 0?**  
It contains newly allocated, generally short-lived objects and is collected frequently.

**35. Can a programmer decide exactly when garbage collection happens?**  
No. The CLR decides when to perform a collection. A programmer can request one, but normally should allow the runtime to manage it.

---

# UNIT 2 — Language Basics and Console Application Development

## Project, solution and Visual Studio IDE

**36. What is Visual Studio?**  
Visual Studio is an Integrated Development Environment (IDE) used to write, build, run, and debug applications.

**37. What is an IDE?**  
An IDE combines tools such as a code editor, build tools, project management, and a debugger in one environment.

**38. What is a project in Visual Studio?**  
A project contains the source files, references, resources, and settings needed to build one application or library.

**39. What is a solution in Visual Studio?**  
A solution is a container that organises one or more related projects.

**40. Differentiate a project and a solution.**  
A project defines one buildable application or library. A solution groups related projects.

**41. Name some common areas of the Visual Studio IDE.**  
Common areas include the code editor, Solution Explorer, Toolbox, Properties window, Error List, Output window, and debugger.

**42. What is Solution Explorer?**  
It displays the solution's projects, files, references, and folders in a tree structure.

**43. What is the Toolbox?**  
The Toolbox contains controls and components that can be added to a designer, especially when designing Windows or Web Forms interfaces.

## C# language, Main method, namespaces and console applications

**44. What is C#?**  
C# is a strongly typed, object-oriented programming language used with the .NET platform.

**45. What is the `Main()` method?**  
In a traditional C# executable, `Main()` is the entry point where program execution begins.

**46. Why is `Main()` declared static in a traditional console program?**  
The runtime can call a static entry point without first creating an object of the class.

**47. What is a namespace?**  
A namespace logically groups related types and helps prevent naming conflicts.

**48. What is the purpose of the `using` keyword for namespaces?**  
A `using` directive imports a namespace so that its types can be used without writing their full namespace-qualified names.

**49. Is a namespace the same as an assembly?**  
No. A namespace is a logical grouping of types. An assembly is a compiled deployment unit that can contain types from one or more namespaces.

**50. What is a console application?**  
It is an application that interacts through a command-line window.

**51. What is `Console.WriteLine()`?**  
It displays text or a value in the console and moves the cursor to the next line.

**52. What is `Console.ReadLine()`?**  
It reads a line of text entered by the user and returns it as a string.

**53. How can a C# program be compiled and executed?**  
It can be built and run from Visual Studio or by using the command-line tools provided by the installed .NET development environment.

**54. What are comments? Name their types.**  
Comments are notes ignored by the compiler. C# supports `//` single-line comments, `/* ... */` multi-line comments, and `///` XML documentation comments.

## Data types, structures, CTS and operators

**55. What is a data type?**  
A data type specifies the kind of value a variable can store and the operations that can be performed on it.

**56. What are value types?**  
Value types store their value directly. Examples include `int`, `char`, `bool`, and structures.

**57. What are reference types?**  
Reference-type variables hold references to objects. Examples include classes, arrays, and strings.

**58. Differentiate value types and reference types.**  
Assigning a value type copies its value. Assigning a reference type copies the reference, so two variables can refer to the same object.

**59. What is a structure in C#?**  
A structure, declared with `struct`, is a value type that can contain data and members such as methods and properties.

**60. How are C# built-in types related to CTS?**  
C# built-in types map to .NET types. For example, C# `int` is an alias for `System.Int32`.

**61. What is an operator?**  
An operator is a symbol that performs an operation on one or more operands.

**62. Name the main categories of operators.**  
Arithmetic, relational, logical, assignment, unary, conditional, and bitwise operators.

**63. Differentiate `=` and `==`.**  
`=` assigns a value. `==` compares values or references according to the type's equality rules.

**64. What are decision-making statements?**  
They select which statements execute based on conditions. Examples are `if`, `if-else`, nested `if`, and `switch`.

**65. What is a `switch` statement?**  
It selects a branch based on the value of an expression and matching case labels.

**66. What is a loop?**  
A loop repeatedly executes a block of code while its condition or iteration rule allows it.

**67. Explain the `for` loop.**  
A `for` loop contains initialisation, a condition, and an iteration expression in its header.

**68. Explain the `while` loop.**  
A `while` loop checks its condition before each iteration and continues while the condition is true.

**69. Explain the `do-while` loop.**  
A `do-while` loop checks its condition after executing the body, so it runs at least once.

**70. Differentiate `break` and `continue`.**  
`break` terminates the nearest loop or switch. `continue` skips the remaining statements in the current loop iteration.

## Arrays, methods and parameters

**71. What is an array?**  
An array stores a fixed number of elements of the same type. Its indexes start at zero.

**72. What is a one-dimensional array?**  
It is a linear collection accessed with one index, such as `values[0]`.

**73. What is a multidimensional array?**  
It is an array with more than one dimension, such as a rectangular two-dimensional array declared using `int[,]`.

**74. What is a jagged array?**  
A jagged array is an array whose elements are themselves arrays. Its inner arrays can have different lengths.

**75. Differentiate multidimensional and jagged arrays.**  
A rectangular multidimensional array has a regular shape. A jagged array contains separate inner arrays that may have different lengths.

**76. What is a method?**  
A method is a named block of code that performs a task and can be called when needed.

**77. What are method parameters?**  
Parameters are variables declared in a method signature that receive information from the caller.

**78. What is pass by value?**  
The method receives a copy of the argument value. Changing the parameter itself does not change the caller's variable.

**79. What is pass by reference?**  
The method works with the caller's variable through a reference parameter, so assigning to that parameter can change the caller's variable.

**80. What is the `ref` keyword?**  
`ref` passes an argument by reference. The variable must be assigned before it is passed.

**81. What is the `out` keyword?**  
`out` passes an argument by reference for output. The method must assign it before returning normally.

**82. Differentiate `ref` and `out`.**  
A `ref` argument must already be initialised. An `out` argument need not be initialised before the call, but the method must assign it.

**83. What are command-line arguments?**  
They are values supplied when starting an application from the command line. A traditional `Main` method receives them through `string[] args`.

## Classes, objects, access, inheritance and keywords

**84. What is a class?**  
A class is a reference type that defines data and behaviour through members such as fields, properties, and methods.

**85. What is an object?**  
An object is an instance of a class.

**86. Differentiate class and object.**  
A class defines a type; an object is an instance created from that type.

**87. What is an access specifier?**  
An access specifier controls where a type or member can be accessed.

**88. Explain `public`.**  
A public member can be accessed wherever its containing type is accessible.

**89. Explain `private`.**  
A private member can be accessed only within its containing type.

**90. Explain `protected`.**  
A protected member can be accessed within its containing class and by derived classes, subject to C# access rules.

**91. Explain `internal`.**  
An internal type or member is accessible within the same assembly.

**92. What is inheritance?**  
Inheritance allows a derived class to reuse and extend accessible members of a base class.

**93. What is a base class?**  
The class from which another class derives is called the base class.

**94. What is a derived class?**  
A class that inherits from another class is called a derived class.

**95. Does C# support multiple inheritance of classes?**  
No. A class can inherit from one base class, but it can implement multiple interfaces.

**96. What is method overriding?**  
Overriding allows a derived class to provide a new implementation of an inherited `virtual` or `abstract` method using `override`.

**97. Differentiate method overloading and overriding.**  
Overloading uses the same method name with different parameter lists. Overriding replaces inherited virtual or abstract behaviour in a derived class.

**98. What is a property?**  
A property provides controlled access to data through `get` and/or `set` accessors.

**99. What does the `get` accessor do?**  
It returns the value of a property.

**100. What does the `set` accessor do?**  
It assigns a value to a property. The assigned value is available through the contextual keyword `value`.

**101. What is the `static` keyword?**  
A static member belongs to the type itself rather than to an individual object.

**102. What is the `this` keyword?**  
`this` refers to the current instance of a class.

**103. What is the `base` keyword?**  
`base` is used in a derived class to access base-class members or call a base-class constructor.

**104. What does `new` mean in a member declaration?**  
It explicitly hides an inherited member with the same name. The `new` keyword is also used to create objects.

**105. What is an abstract class?**  
An abstract class cannot be instantiated directly. It can contain abstract members for derived classes to implement.

**106. What is a sealed class?**  
A sealed class cannot be used as a base class.

**107. What is a string?**  
A string is a sequence of characters represented by `System.String` in .NET.

**108. What does string immutability mean?**  
A string's contents cannot be changed after the string object is created. Operations that appear to modify a string produce another string.

**109. Name common string operations.**  
Examples include `Length`, `ToUpper()`, `ToLower()`, `Trim()`, `Substring()`, `Replace()`, `Contains()`, `IndexOf()`, and `Split()`.

---

# UNIT 3 — Advanced C# Programming

## Interfaces

**110. What is an interface?**  
An interface defines a contract that implementing types agree to provide.

**111. How does a class implement an interface?**  
The class names the interface after a colon and implements the required interface members.

**112. Can a class implement multiple interfaces?**  
Yes. A class can implement more than one interface.

**113. What is multiple interface inheritance?**  
It means a class or interface can implement or inherit contracts from multiple interfaces. This provides multiple contracts without multiple base classes.

**114. Differentiate an interface and an abstract class.**  
An abstract class is a base class that can share implementation and state. An interface defines a contract, and a class can implement multiple interfaces.

## Delegates and events

**115. What is a delegate?**  
A delegate is a type-safe reference to a method with a compatible parameter list and return type.

**116. Why are delegates used?**  
They allow methods to be passed as values and are used for callbacks and event handling.

**117. What is a single-cast delegate?**  
A single-cast delegate refers to one method.

**118. What is a multicast delegate?**  
A multicast delegate can refer to multiple methods. Invoking it calls the methods in its invocation list.

**119. What is an event?**  
An event is a mechanism through which a class notifies subscribers that something has happened.

**120. What is the relationship between delegates and events?**  
An event uses a delegate type to define the handler signature and provides a controlled notification mechanism.

**121. What is an event handler?**  
An event handler is a method that executes in response to an event and has a compatible signature.

**122. Explain the event-handling mechanism.**  
A publisher declares an event. A subscriber attaches a compatible handler. When the publisher raises the event, the subscribed handler is invoked.

## Exception handling

**123. What is an exception?**  
An exception is an object representing an error or unexpected condition during program execution.

**124. What is exception handling?**  
It is the process of responding to runtime errors so that an application can handle failures appropriately.

**125. Name some common exception types.**  
Examples include `NullReferenceException`, `DivideByZeroException`, `FormatException`, and `IndexOutOfRangeException`.

**126. What is a `try` block?**  
It contains code that may throw an exception.

**127. What is a `catch` block?**  
It handles an exception thrown from the associated `try` block when the exception type matches.

**128. What is a `finally` block?**  
It contains cleanup or finalisation code that normally runs whether or not an exception occurs.

**129. Can one try block have multiple catch blocks?**  
Yes. Different catch blocks can handle different exception types. More specific exception types should be listed before broader ones.

**130. What is a custom exception?**  
It is an application-defined exception class, generally derived from `Exception`, used to represent a particular application error.

**131. What is the `throw` keyword?**  
It raises an exception. A bare `throw;` inside a catch block rethrows the current exception.

## Lambda expressions and LINQ

**132. What is a lambda expression?**  
A lambda expression is a concise way to write an anonymous function.

**133. What is the syntax of a lambda expression?**  
A common form is `(parameters) => expression`. A block body can also be used: `(parameters) => { statements; }`.

**134. What does `=>` mean?**  
It is the lambda operator, separating the input parameters from the expression or statement body.

**135. What is LINQ?**  
LINQ stands for Language Integrated Query. It provides a consistent way to query data sources, including in-memory collections.

**136. Why is LINQ useful?**  
It makes operations such as filtering, selecting, and sorting data more readable and expressive.

**137. What is a LINQ query used for?**  
It retrieves or transforms data from a supported data source.

**138. What does `Where()` do?**  
It filters a sequence and returns elements that satisfy a condition.

**139. What does `Select()` do?**  
It projects each element into a selected value or new form.

**140. What does `OrderBy()` do?**  
It sorts a sequence in ascending order according to a key.

**141. What is the difference between a lambda expression and LINQ?**  
A lambda expression is a way to write an anonymous function. LINQ is a query technology that often uses lambda expressions to express filtering and projection logic.

## Multithreading

**142. What is a thread?**  
A thread is a path of execution within a process.

**143. What is multithreading?**  
Multithreading is the ability of a process to execute multiple threads of control.

**144. Why is multithreading used?**  
It can allow independent tasks to make progress concurrently and help an application remain responsive.

**145. How can a thread be created in C#?**  
Using the syllabus-level `System.Threading` approach, create a `Thread` object with a thread-start method and call `Start()`.

**146. What does `Start()` do?**  
It starts execution of the method associated with the thread.

**147. What does `Join()` do?**  
It makes the calling thread wait until the specified thread finishes.

**148. Name common thread lifecycle states.**  
Commonly discussed states include Unstarted, Running, WaitSleepJoin, and Stopped. Exact state APIs depend on the .NET version.

**149. What is a race condition?**  
It occurs when the result depends on the unpredictable timing or order of concurrent operations on shared data.

**150. Why must shared data be handled carefully in multithreading?**  
Multiple threads may access or modify the same data at the same time, producing inconsistent or incorrect results.

---

# UNIT 4 — Generics and Collections

## Generics

**151. What are generics?**  
Generics allow classes, methods, interfaces, and other types to work with a type supplied as a parameter.

**152. What are the advantages of generics?**  
They provide type safety, reduce explicit casting, and allow reusable code for different data types.

**153. What is a generic type?**  
A generic type declares one or more type parameters, such as `List<T>`, where `T` represents the type supplied by the user.

**154. What is a generic class?**  
A generic class is a class declared with a type parameter, for example `class Box<T>`.

## Generic collections

**155. What is a collection?**  
A collection is an object used to store and manage a group of elements.

**156. What is `List<T>`?**  
It is a generic, resizable collection that stores elements of a specified type and supports index-based access.

**157. What is `Dictionary<TKey, TValue>`?**  
It stores key-value pairs. Each key must be unique in the dictionary.

**158. What is `Queue<T>`?**  
It is a FIFO collection: First In, First Out.

**159. What is `Stack<T>`?**  
It is a LIFO collection: Last In, First Out.

**160. Differentiate Queue and Stack.**  
A queue removes the oldest inserted item first. A stack removes the most recently inserted item first.

## Non-generic collections and collection handling

**161. What is a non-generic collection?**  
It is a collection that does not use a generic type parameter to enforce the element type.

**162. What is `ArrayList`?**  
It is a non-generic, dynamically sized collection that stores elements as objects.

**163. What is `Hashtable`?**  
It is a non-generic collection that stores key-value pairs using hashing.

**164. Differentiate `List<T>` and `ArrayList`.**  
`List<T>` is generic and type-safe. `ArrayList` is non-generic and stores elements as objects, so casting may be required.

**165. Differentiate `Dictionary<TKey,TValue>` and `Hashtable`.**  
`Dictionary<TKey,TValue>` is generic and type-safe. `Hashtable` is non-generic.

**166. How do you add an element to a List?**  
Use `Add()`, for example `numbers.Add(10);`.

**167. How do you remove an element from a List?**  
Use `Remove(value)`, `RemoveAt(index)`, or `Clear()` depending on the requirement.

**168. How do you iterate through a collection?**  
Use a `foreach` loop, for example `foreach (var item in collection) { ... }`.

**169. What is the difference between `Count` and `Capacity` in a List?**  
`Count` is the number of stored elements. `Capacity` is the amount of internal storage currently available before the List needs to grow.

---

# UNIT 5 — Web Programming Concepts

**170. What is a web server?**  
A web server receives HTTP requests and returns HTTP responses. It can serve static content and process requests for dynamic applications.

**171. What is a web browser?**  
A web browser is client software that sends requests to web servers and displays the returned web content.

**172. Explain the client-server model.**  
The browser acts as the client and sends a request. The server processes the request and returns a response.

**173. What is HTTP?**  
HTTP stands for Hypertext Transfer Protocol. It is used for communication between web clients and servers.

**174. What is an HTTP request?**  
An HTTP request is a message sent by a client. It contains a method, resource target, headers, and sometimes a body.

**175. What is an HTTP response?**  
An HTTP response is a message sent by a server. It contains a status code, headers, and sometimes a body.

**176. What are the main parts of an HTTP request?**  
The request line, headers, and optional message body.

**177. What are the main parts of an HTTP response?**  
The status line, headers, and optional response body.

**178. Name common HTTP methods.**  
GET, POST, PUT, PATCH, and DELETE are common HTTP methods.

**179. What is a status code?**  
It is a numeric code that indicates the result of an HTTP request. For example, 200 indicates success and 404 indicates that the requested resource was not found.

**180. Differentiate GET and POST.**  
GET is commonly used to retrieve a resource. POST is commonly used to submit data for processing.

**181. What is IIS?**  
IIS stands for Internet Information Services. It is Microsoft's web server software.

**182. What is the role of IIS in hosting an ASP.NET application?**  
IIS accepts web requests and hosts the configured web application, passing requests through the appropriate ASP.NET processing pipeline.

**183. What is ASP.NET?**  
ASP.NET is Microsoft's framework for building dynamic web applications on .NET.

**184. What is ASP.NET Web Forms?**  
It is a page-based ASP.NET model that uses `.aspx` pages, server controls, code-behind files, and an event-driven programming approach.

**185. What is the relationship between ASP.NET and the .NET Framework?**  
ASP.NET provides web application functionality, while the .NET Framework supplies the runtime and class libraries used by the application.

---

# UNIT 6 — Designing Web Application

## ASP.NET page structure and application execution

**186. What is an ASP.NET Web Forms page?**  
It is commonly an `.aspx` file containing markup and server-control declarations. Its server-side logic can be placed in a code-behind file.

**187. What is a code-behind file?**  
It is the C# file associated with an ASP.NET page. It contains server-side logic and event handlers.

**188. What is the Page directive?**  
The `@ Page` directive at the top of an `.aspx` file specifies page-related settings such as language and code-behind association.

**189. What does `runat="server"` mean?**  
It marks an element or control to be processed on the server and made accessible to server-side code.

**190. What is the ASP.NET page lifecycle?**  
It is the sequence of stages a Web Forms page passes through while processing a request, including initialisation, loading, event handling, rendering, and unloading.

**191. What is `Page_Load`?**  
It is the page Load event handler, commonly used to initialise page data.

**192. What is `IsPostBack`?**  
It indicates whether the page is being loaded as a result of a postback or as an initial request.

**193. Why is `IsPostBack` checked in `Page_Load`?**  
It is commonly used to perform initial setup or data binding only on the first request rather than repeating it on every postback.

**194. What is postback?**  
A postback occurs when a page submits data back to the server for processing.

**195. What is AutoPostBack?**  
It is a property on supported ASP.NET server controls. When enabled, a change in the control can automatically submit the page to the server.

**196. Differentiate PostBack and AutoPostBack.**  
PostBack is the general process of submitting a page back to the server. AutoPostBack is a control property that triggers that submission automatically when the control value changes.

## ASP.NET controls

**197. What are standard controls?**  
They are common Web Forms controls such as Label, TextBox, Button, CheckBox, RadioButton, and HyperLink.

**198. What is a Label control?**  
It displays text on a Web Forms page.

**199. What is a TextBox control?**  
It accepts text input from the user. Its `Text` property is used to read or set the text.

**200. What is a Button control?**  
It submits the page and can raise a server-side Click event.

**201. What is a DropDownList control?**  
It displays a list of choices from which the user can select an item.

**202. What is a CheckBox control?**  
It represents an option that can be checked or unchecked.

**203. What is a RadioButton control?**  
It represents an option that can be selected as part of a group of mutually exclusive choices.

**204. What are HTML controls?**  
They are standard HTML elements. When marked with `runat="server"`, they can be accessed and processed by server-side ASP.NET code.

**205. Differentiate HTML controls and Web server controls.**  
HTML controls are standard HTML elements, optionally made server-accessible with `runat="server"`. Web server controls are ASP.NET controls with server-side properties, events, and rendering behaviour.

**206. What are navigation controls?**  
They help users navigate a website. Examples include Menu, TreeView, and SiteMapPath.

**207. What are rich controls?**  
They provide more advanced interface functionality. Examples commonly covered in Web Forms include Calendar and AdRotator.

**208. What are Login controls?**  
They are Web Forms controls that provide user-interface features for common authentication tasks.

**209. Name common Login controls.**  
Login, LoginView, LoginStatus, LoginName, CreateUserWizard, and PasswordRecovery.

**210. What are validation controls?**  
They validate user input on a Web Forms page and display errors when input does not satisfy specified rules.

**211. Name the ASP.NET validation controls.**  
RequiredFieldValidator, RangeValidator, CompareValidator, RegularExpressionValidator, CustomValidator, and ValidationSummary.

**212. What is RequiredFieldValidator?**  
It checks that the user has entered a value in the associated input control.

**213. What is RangeValidator?**  
It checks whether a value falls within a specified minimum and maximum range.

**214. What is CompareValidator?**  
It compares an input value with another control, a constant value, or a specified data type.

**215. What is RegularExpressionValidator?**  
It checks whether the input matches a specified regular-expression pattern.

**216. What is CustomValidator?**  
It allows the developer to define application-specific validation logic.

**217. What is ValidationSummary?**  
It displays a summary of validation error messages from validation controls on a page.

**218. What is a validation group?**  
It groups validation controls with a control that triggers validation, allowing different parts of a page to be validated separately.

## User controls, Master Pages and themes

**219. What is a Web User Control?**  
It is a reusable component for an ASP.NET Web Forms page, usually stored in an `.ascx` file.

**220. Why are User Controls used?**  
They allow a repeated section of interface and its related behaviour to be developed once and reused.

**221. What is a Master Page?**  
A Master Page defines a common layout shared by multiple Web Forms pages, such as a header, navigation area, and footer.

**222. What is a ContentPlaceHolder?**  
It defines a region in a Master Page where a content page supplies its page-specific content.

**223. What is a content page?**  
It is a page that uses a Master Page and supplies content for its ContentPlaceHolder regions.

**224. Differentiate Master Page and User Control.**  
A Master Page defines the overall shared layout of pages. A User Control is a reusable component placed inside a page.

**225. What is a theme in ASP.NET?**  
A theme is a collection of appearance-related resources used to give pages and controls a consistent look.

**226. What is a skin file?**  
A skin file defines appearance-related property settings for ASP.NET server controls within a theme.

**227. Why are themes used?**  
They help maintain a consistent appearance across pages and make it easier to apply common control styling.

---

# UNIT 7 — Data Access Using ADO.NET

## Overview and architecture

**228. What is ADO.NET?**  
ADO.NET is the .NET data-access technology used to connect to data sources, execute commands, and retrieve or modify data.

**229. What is the role of ADO.NET?**  
It provides classes for database connectivity, command execution, reading query results, and working with data in connected or disconnected form.

**230. What are the main parts of ADO.NET architecture?**  
ADO.NET includes data-provider objects and disconnected data classes. Common provider objects are Connection, Command, DataReader, and DataAdapter; disconnected classes include DataSet and DataTable.

**231. What is a data provider?**  
A data provider is a set of classes that allows an application to communicate with a particular data source.

**232. Name the main ADO.NET objects in the syllabus.**  
Connection, DataReader, DataSet, DataAdapter, DataTable, DataColumn, DataRow, DataRelation, and DataView. The Command object is also used to execute database commands.

**233. What is the Connection object?**  
It establishes a connection between the application and a database or other data source.

**234. What is a connection string?**  
It contains the information needed to connect to a data source, such as server name, database name, and authentication details.

**235. Why is a connection string required?**  
It tells the data provider where the data source is and how the application should connect to it.

**236. What is a Command object?**  
It represents a SQL statement or stored procedure to execute against a data source.

## Connected and disconnected models

**237. What is the connected model?**  
In the connected model, the application keeps the database connection open while it reads data, commonly using a DataReader.

**238. What is the disconnected model?**  
In the disconnected model, data is fetched into an in-memory structure such as a DataSet or DataTable. The application can work with that data after the database connection is closed.

**239. Differentiate connected and disconnected models.**  
The connected model keeps a connection open while reading. The disconnected model retrieves data into memory and does not require the connection to remain open while the application works with that copy.

**240. What is a DataReader?**  
A DataReader provides fast, forward-only, read-only access to query results while the database connection remains open.

**241. What does forward-only mean?**  
It means the reader moves from the current record to the next record and does not move backwards.

**242. What does read-only mean in DataReader?**  
It means the reader is used to retrieve records, not to edit the returned records directly.

**243. What is a DataSet?**  
A DataSet is an in-memory, disconnected representation of data. It can contain multiple DataTables and relations.

**244. What is a DataAdapter?**  
A DataAdapter acts as a bridge between a data source and a DataSet or DataTable. It can fill data and apply updates through configured commands.

**245. Differentiate DataReader and DataSet.**  
DataReader is connected, forward-only, and read-only. DataSet is disconnected, in-memory, and can contain multiple tables.

**246. Differentiate DataAdapter and DataReader.**  
DataReader streams query results while the connection is open. DataAdapter transfers data between the data source and disconnected structures such as DataSet.

## DataTable and related objects

**247. What is a DataTable?**  
It represents one in-memory table containing rows and columns.

**248. What is a DataColumn?**  
It represents a column in a DataTable and defines information such as its name and data type.

**249. What is a DataRow?**  
It represents one record or row in a DataTable.

**250. What is a DataRelation?**  
It defines a relationship between tables in a DataSet, commonly using related parent and child columns.

**251. What is a DataView?**  
It provides a customised view of the rows in a DataTable, including sorting and filtering.

**252. Differentiate DataTable and DataSet.**  
A DataTable represents one table. A DataSet can contain multiple DataTables and relations between them.

## CRUD operations

**253. What is CRUD?**  
CRUD stands for Create, Read, Update, and Delete, the four basic operations on stored data.

**254. Which SQL statements are used for CRUD?**  
INSERT creates records, SELECT reads records, UPDATE modifies records, and DELETE removes records.

**255. How is an INSERT operation performed using ADO.NET?**  
Create a connection and command with an INSERT statement, add parameters, open the connection, and execute the command.

**256. How is a SELECT operation performed using ADO.NET?**  
Create a connection and command with a SELECT statement, open the connection, and retrieve results using a DataReader or DataAdapter.

**257. How is an UPDATE operation performed using ADO.NET?**  
Create a parameterised UPDATE command, open the connection, and execute the command.

**258. How is a DELETE operation performed using ADO.NET?**  
Create a parameterised DELETE command, open the connection, and execute the command.

**259. What is `ExecuteNonQuery()`?**  
It executes a command that does not return a result set, commonly INSERT, UPDATE, or DELETE. It generally returns the number of affected rows.

**260. What is `ExecuteReader()`?**  
It executes a command and returns a DataReader to read the result set.

**261. What is `ExecuteScalar()`?**  
It executes a command and returns the first column of the first row, commonly for a single value such as a count.

**262. Why should parameters be used in SQL commands?**  
Parameters help prevent SQL injection by treating supplied values as data rather than executable SQL, and they handle values and data types more reliably.

**263. What is SQL injection?**  
It is an attack in which malicious input changes the meaning of a dynamically constructed SQL statement.

**264. Why should a database connection be closed or disposed?**  
It releases database resources and allows the connection to be reused by connection pooling when enabled.

---

# UNIT 8 — State Management

**265. What is state management?**  
State management is the process of preserving information across multiple HTTP requests.

**266. Why is state management needed?**  
HTTP is stateless, meaning each request is treated independently. State management preserves information such as user choices or page values across requests.

**267. What are the two main categories of ASP.NET state management?**  
Client-side state management and server-side state management.

**268. What is client-side state management?**  
The state is stored on or sent by the client. Examples include ViewState, cookies, hidden fields, and query strings.

**269. What is server-side state management?**  
The state is stored on the server. Examples include Session state and Application state.

**270. What is ViewState?**  
ViewState preserves page and control values between postbacks on the same ASP.NET Web Forms page. It is stored in a hidden field in the page.

**271. What is a hidden field?**  
It is an HTML form field that is not visibly displayed but can submit a value to the server with the form.

**272. What is a cookie?**  
A cookie is a small piece of data stored by the browser and sent with matching requests to the website.

**273. What is a query string?**  
It is the part of a URL after `?` that carries key-value parameters, for example `Details.aspx?id=10`.

**274. What is Session state?**  
Session state stores user-specific information on the server across requests during a user's session.

**275. What is Application state?**  
Application state stores data shared by users of an ASP.NET application during the application's lifetime.

**276. Differentiate Session and Application state.**  
Session state is associated with an individual user's session. Application state is shared across users of the application.

**277. Differentiate ViewState and Session state.**  
ViewState is page-specific and travels with the page in a hidden field. Session state is stored on the server and is associated with a user's session.

**278. Differentiate cookies and Session state.**  
Cookies are stored by the browser. Session data is stored on the server, while the browser commonly holds a session identifier.

**279. What is one limitation of query strings?**  
Their values are visible in the URL and can be modified by the user, so they should not contain sensitive information.

**280. What is one limitation of ViewState?**  
It can increase page size because its data is sent between the browser and server during postbacks.

---

# FINAL PART — Project and Visual Studio File Concepts

These questions are intentionally placed last, as requested. Exact files and folders can vary depending on whether the project is an ASP.NET Web Application or an ASP.NET Web Site and on the Visual Studio version used in the lab.

**281. What is a `.sln` file?**  
A `.sln` file is a Visual Studio solution file. It organises one or more projects and stores solution-level information.

**282. What is a `.csproj` file?**  
A `.csproj` file is a C# project file. It stores project configuration, build settings, references, and information about source files and resources.

**283. Differentiate `.sln` and `.csproj`.**  
The `.sln` file groups projects into a solution. The `.csproj` file defines an individual C# project.

**284. What is `Web.config`?**  
It is an XML configuration file used by ASP.NET applications on the .NET Framework. It can contain application settings, connection strings, authentication settings, and other configuration.

**285. Why is `Web.config` important?**  
It keeps application configuration separate from source code and allows settings to be managed centrally.

**286. What is the `connectionStrings` section in `Web.config`?**  
It stores named database connection strings that application code can retrieve by name.

**287. What is the `appSettings` section in `Web.config`?**  
It stores simple key-value application settings.

**288. What is the difference between `App.config` and `Web.config`?**  
In traditional .NET Framework projects, `App.config` is commonly used by console and desktop applications, while `Web.config` is used by ASP.NET web applications.

**289. What is an `.aspx` file?**  
It is an ASP.NET Web Forms page containing markup and server-control declarations.

**290. What is an `.aspx.cs` file?**  
It is the C# code-behind file associated with an `.aspx` page and contains server-side logic and event handlers.

**291. What is an `.aspx.designer.cs` file?**  
It is a generated file containing declarations for server controls on the page, allowing code-behind code to access them.

**292. What is an `.ascx` file?**  
It defines an ASP.NET Web Forms User Control.

**293. What is a `.master` file?**  
It defines an ASP.NET Master Page that provides a common layout for content pages.

**294. What is the `Bin` folder?**  
In a traditional ASP.NET application, it commonly contains compiled application assemblies and referenced DLL files.

**295. What is the `App_Code` folder?**  
In ASP.NET Web Site projects, it is a special folder for source code that ASP.NET compiles and makes available to the application. Its role depends on the project model.

**296. What is the `App_Data` folder?**  
It is commonly used to store application data files, such as local database files, that are not intended to be served directly as normal web content.

**297. What is a project reference?**  
A project reference allows one project to use types and functionality from another project.

**298. What is Build in Visual Studio?**  
Build compiles the project and produces its output, reporting compilation errors and warnings.

**299. What is Rebuild?**  
Rebuild cleans the previous build output and then builds the project again.

**300. What is Clean?**  
Clean removes generated build output from the project.

**301. What is debugging?**  
Debugging is the process of finding and fixing errors by running the application under a debugger and inspecting its execution.

**302. What is a breakpoint?**  
A breakpoint pauses program execution at a selected line so the developer can inspect variables and program flow.

**303. What is the difference between a compile-time error and a runtime error?**  
A compile-time error is detected during compilation, such as a syntax or type error. A runtime error occurs while the application is executing.

**304. What is the purpose of the `using` directive in a code-behind file?**  
It imports namespaces so their types can be used without writing fully qualified names.

**305. What would you check if an ASP.NET page does not run?**  
Check the startup project and start page, build errors, page and code-behind association, `Web.config`, web-server configuration, and the error message shown by Visual Studio or the browser.

---

# RAPID REVISION — Important Differences

| Concepts | Difference to remember |
|---|---|
| CLR vs FCL | CLR executes and manages code; FCL provides reusable classes and APIs. |
| CTS vs CLS | CTS defines the type system; CLS defines common language interoperability rules. |
| GAC vs local application folder | GAC is a machine-wide store for shared .NET Framework assemblies; a local folder stores application-specific files. |
| JIT vs garbage collection | JIT converts IL into native code; garbage collection reclaims unreachable managed objects. |
| Value type vs reference type | Value assignment copies the value; reference assignment copies the reference. |
| `ref` vs `out` | `ref` requires an initialised argument; `out` must be assigned by the called method. |
| `for` vs `while` | `for` groups initialisation, condition and iteration; `while` checks a condition before each iteration. |
| Multidimensional vs jagged array | Rectangular dimensions versus arrays of arrays that can have different lengths. |
| Class vs object | Class is a type definition; object is an instance. |
| Overloading vs overriding | Different parameter lists versus redefining inherited virtual behaviour. |
| Abstract vs sealed class | Abstract cannot be instantiated directly; sealed cannot be inherited. |
| Interface vs abstract class | A class can implement multiple interfaces but inherit from only one base class. |
| Delegate vs event | Delegate references compatible methods; event provides a notification mechanism. |
| `try` vs `catch` vs `finally` | Risky code; exception handler; cleanup/final code. |
| Lambda vs LINQ | Lambda is an anonymous function syntax; LINQ is a query technology. |
| Queue vs Stack | FIFO versus LIFO. |
| Generic vs non-generic collection | Generic collections provide type safety; non-generic collections store objects. |
| Browser vs web server | Browser sends requests and displays responses; server processes requests and responds. |
| GET vs POST | GET commonly retrieves; POST commonly submits data for processing. |
| PostBack vs AutoPostBack | PostBack is a page submission to the server; AutoPostBack triggers it automatically when a supported control changes. |
| HTML control vs Web server control | HTML element versus ASP.NET control with server-side behaviour. |
| Master Page vs User Control | Shared page layout versus reusable page component. |
| DataReader vs DataSet | Connected, forward-only reader versus disconnected in-memory data. |
| DataAdapter vs DataReader | Transfers data to/from disconnected structures versus reads result rows directly. |
| DataTable vs DataSet | One table versus a collection of tables and relations. |
| Connected vs disconnected model | Connection stays open while reading versus data is fetched for later in-memory use. |
| Session vs Application | Per-user state versus application-wide shared state. |
| ViewState vs QueryString | Page state in a hidden field versus values in the URL. |
| `.sln` vs `.csproj` | Solution groups projects; project defines one buildable project. |
| `.aspx` vs `.aspx.cs` | Page markup versus C# code-behind. |

---

# SHORT CODE EXAMPLES TO PRACTISE

## 1. Console input and output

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

**Be ready to explain:** `Main()` is the entry point, `Write()` displays a prompt, `ReadLine()` accepts input, and `WriteLine()` displays output.

## 2. `ref` and `out`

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

**Be ready to explain:** `ref` passes an already initialised variable by reference. `out` requires the method to assign a value before returning.

## 3. Class, object and property

```csharp
class Student
{
    public string Name { get; set; }
}

Student student = new Student();
student.Name = "Asha";
Console.WriteLine(student.Name);
```

**Be ready to explain:** `Student` is the class, `student` is an object, and `Name` is a property with get and set accessors.

## 4. Inheritance and overriding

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

**Be ready to explain:** `Dog` inherits from `Animal` and overrides its virtual method.

## 5. Interface implementation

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

**Be ready to explain:** `Report` implements the contract declared by `IPrintable`.

## 6. Exception handling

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

**Be ready to explain:** `try` contains risky code, `catch` handles a matching exception, and `finally` performs final or cleanup actions.

## 7. Lambda and LINQ

```csharp
using System.Linq;

int[] numbers = { 1, 2, 3, 4, 5 };
var evenNumbers = numbers.Where(n => n % 2 == 0);
```

**Be ready to explain:** `Where()` filters the sequence. The lambda expression checks whether each number is even.

## 8. Generic List

```csharp
using System.Collections.Generic;

List<string> names = new List<string>();
names.Add("Asha");
names.Add("Ravi");

foreach (string name in names)
{
    Console.WriteLine(name);
}
```

**Be ready to explain:** `List<string>` stores strings, `Add()` inserts elements, and `foreach` iterates through them.

## 9. ADO.NET connected-read pattern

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

**Be ready to explain:** The connection opens, the parameterised command executes, and the DataReader reads rows while the connection remains open. This example uses SQL Server classes and requires the appropriate SQL client reference for the project's framework version.

---

# LAST-MINUTE VIVA CHECKLIST

- [ ] Explain CLR, FCL, CTS, CLS, IL and .NET architecture.
- [ ] Explain GAC, reflection, JIT types and garbage collection.
- [ ] Explain project, solution, Visual Studio IDE, `Main()`, namespaces and `using`.
- [ ] Write basic C# code using data types, operators, decisions, loops and arrays.
- [ ] Explain pass by value, `ref`, `out`, command-line arguments and methods.
- [ ] Explain classes, objects, access specifiers, inheritance and overriding.
- [ ] Explain properties and `static`, `this`, `base`, `new`, `abstract`, `sealed`.
- [ ] Explain interfaces, delegates, events, exception handling, lambdas and LINQ.
- [ ] Explain threads and their lifecycle.
- [ ] Explain generics, List, Dictionary, Queue, Stack, ArrayList and Hashtable.
- [ ] Explain web server, browser, HTTP request/response, IIS and ASP.NET.
- [ ] Explain Web Forms page structure, postback and AutoPostBack.
- [ ] Identify standard, HTML, navigation, rich, login and validation controls.
- [ ] Explain User Controls, Master Pages and themes.
- [ ] Explain ADO.NET architecture, connected/disconnected models and each listed data object.
- [ ] Explain INSERT, SELECT, UPDATE and DELETE using ADO.NET.
- [ ] Explain client-side and server-side state management.
- [ ] Explain `.sln`, `.csproj`, `Web.config`, `.aspx`, code-behind and related project files.

**Scope note:** The questions are based on the supplied curriculum. Where behaviour depends on the exact .NET Framework or Visual Studio version, follow the version used in your university lab.

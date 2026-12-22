# 🟦 CE545 – Enterprise Computing Through .NET Frameworks
## Viva Preparation: 200 Basic-to-Advanced Questions with Short Answers
**Topics:** C#, .NET Framework, ASP.NET Web Forms, ADO.NET, IIS, State Management, debugging, deployment.

> Use this as a rapid revision guide. Answers are intentionally concise for oral viva; expand with examples if your professor asks “why?” or “how?”.

---

## 🟣 Unit 1 – Introduction to .NET Technologies (1–25)

1. **What is .NET?** — A Microsoft development platform for building and running applications such as desktop, web, API and console applications.
2. **What is the .NET Framework?** — A Windows-oriented platform containing the CLR and framework libraries for developing and executing applications.
3. **What is the CLR?** — Common Language Runtime; it executes managed code and provides services such as memory management, exception handling and security-related runtime services.
4. **What is managed code?** — Code that executes under CLR supervision and benefits from its runtime services.
5. **What is unmanaged code?** — Code that executes outside CLR management, such as traditional native code.
6. **What is the .NET Framework architecture?** — Typically includes language compilers, CTS/CLS, CLR, framework libraries and application layers.
7. **What is the CLR’s role?** — It loads assemblies, manages execution, JIT-compiles IL, manages memory and handles exceptions.
8. **What is IL/MSIL/CIL?** — Intermediate language produced by .NET compilers before runtime compilation to native machine code.
9. **What is JIT compilation?** — Just-In-Time compilation converts IL into native machine code when needed at runtime.
10. **Name common JIT types.** — Traditional/normal JIT, pre-JIT and economizing JIT (names/behaviour may vary by runtime version).
11. **What is pre-JIT?** — Compiles methods ahead of execution, commonly associated with NGen in older .NET Framework environments.
12. **What is normal JIT?** — Compiles a method to native code when it is first needed.
13. **What is the GAC?** — Global Assembly Cache, a machine-wide store for shared .NET Framework assemblies.
14. **Why is GAC used?** — To share assemblies among applications and support centrally managed/versioned assemblies.
15. **What is an assembly?** — A deployable unit of .NET code/resources containing metadata and usually IL.
16. **What is assembly metadata?** — Information describing types, members, references, version and other assembly details.
17. **What is a DLL?** — A library file that can contain reusable code and types.
18. **What is an EXE?** — An executable assembly or application entry point file.
19. **What is garbage collection?** — CLR-managed reclamation of memory occupied by unreachable managed objects.
20. **What are GC generations?** — Gen 0, Gen 1 and Gen 2, used to organize object collection based on object lifetime.
21. **Why are generations used?** — Most objects die young; collecting younger generations frequently can be more efficient.
22. **What is reflection?** — Inspecting type, assembly and member metadata at runtime.
23. **Give a use of reflection.** — Discovering types/methods, building plugin systems or inspecting attributes.
24. **Name application types built with .NET.** — Console, desktop, web, Web API, services and other application types depending on runtime/platform.
25. **What is the difference between .NET Framework and modern .NET?** — .NET Framework is the older Windows-focused framework; modern .NET is cross-platform and unified, with different tooling and compatibility.

## 🟣 Unit 2 – C# Language Basics and Console Applications (26–65)

26. **What is C#?** — A modern, strongly typed, object-oriented programming language commonly used with .NET.
27. **What is a project?** — A buildable unit containing source files, resources, configuration and dependencies.
28. **What is a solution?** — A Visual Studio container that can organize multiple related projects.
29. **What is Visual Studio?** — An IDE for coding, building, debugging, testing and managing applications.
30. **What is the `Main()` method?** — A traditional entry point for a C# executable program.
31. **What is a namespace?** — A logical grouping and naming scope for types.
32. **What does `using` do?** — Allows types in a namespace to be referenced without fully qualifying their names; it can also be used for resource disposal.
33. **What is a comment?** — Text ignored by the compiler, used to explain code.
34. **Types of comments in C#?** — `//` single-line, `/* ... */` block and `///` XML documentation comments.
35. **What is a data type?** — A classification defining the data a variable can store and operations allowed on it.
36. **Value types vs reference types?** — Value types hold values (or their value storage); reference types hold references to objects.
37. **Examples of value types?** — `int`, `float`, `bool`, `char`, structs and enums.
38. **Examples of reference types?** — Classes, arrays, strings, delegates and interfaces (interface variables refer to implementing objects).
39. **What is CTS?** — Common Type System, defining types and type rules that .NET languages share.
40. **What is CLS?** — Common Language Specification, a set of rules for language interoperability.
41. **What is a variable?** — A named storage location or value binding used by a program.
42. **What is a constant?** — A value declared with `const` that is fixed at compile time.
43. **What is `var`?** — Local-variable type inference; the compiler determines the type from the initializer.
44. **What is type casting?** — Converting a value from one type to another.
45. **Implicit vs explicit conversion?** — Implicit conversions are allowed without a cast when safe/defined; explicit conversions require a cast or conversion operation.
46. **What are operators?** — Symbols or keywords that perform operations on values.
47. **Name operator categories.** — Arithmetic, comparison, logical, assignment, bitwise, conditional and unary operators.
48. **What is the ternary operator?** — `condition ? value1 : value2`, a compact conditional expression.
49. **What is decision-making?** — Choosing code paths using constructs such as `if`, `else` and `switch`.
50. **What is a loop?** — A control structure that repeats code while a condition or iteration rule applies.
51. **Name C# loops.** — `for`, `foreach`, `while` and `do-while`.
52. **Difference between `while` and `do-while`?** — `while` checks before the body; `do-while` executes the body at least once.
53. **What is `break`?** — Exits the nearest loop or switch.
54. **What is `continue`?** — Skips to the next loop iteration.
55. **What is an array?** — A fixed-length collection of elements of the same declared type.
56. **Types of arrays?** — Single-dimensional, multidimensional rectangular and jagged arrays.
57. **What is a jagged array?** — An array whose elements are themselves arrays, potentially with different lengths.
58. **What is a method?** — A named block of code that can accept parameters and return a result.
59. **What is method overloading?** — Defining methods with the same name but different parameter signatures.
60. **What is pass by value?** — The method receives a copy of the argument value.
61. **What is `ref`?** — A parameter modifier that passes a variable by reference; it must be initialized before passing.
62. **What is `out`?** — A parameter modifier for a value assigned by the method before it returns.
63. **What are command-line arguments?** — Values passed to an executable when it is launched; often received through `Main(string[] args)`.
64. **What is a class?** — A type definition describing data and behaviour.
65. **What is an object?** — An instance of a class or another reference/value type.

## 🟣 Unit 2 – OOP, Classes and Strings (66–90)

66. **What is encapsulation?** — Combining data and methods and controlling access to internal state.
67. **What is abstraction?** — Exposing essential behaviour while hiding implementation details.
68. **What is inheritance?** — Deriving a type from another type to reuse or specialize behaviour.
69. **What is polymorphism?** — Using a common interface/base type with different implementations or behaviours.
70. **What are access modifiers?** — Keywords controlling visibility, such as `public`, `private`, `protected` and `internal`.
71. **What is `private`?** — A member is accessible within its containing type, subject to language rules.
72. **What is `public`?** — A member is accessible wherever its containing type and member are accessible.
73. **What is `protected`?** — A member is accessible in its containing type and derived types.
74. **What is `internal`?** — Accessible within the same assembly.
75. **What is a constructor?** — A special member used to initialize an object when it is created.
76. **Can constructors have parameters?** — Yes; constructors can be overloaded.
77. **What is a destructor/finalizer?** — A finalization method that may run when the GC finalizes an object; timing is nondeterministic.
78. **What is method overriding?** — A derived class provides a replacement implementation for an inherited virtual/abstract member.
79. **What is `virtual`?** — Allows a base-class method/property to be overridden.
80. **What is `override`?** — Declares a derived implementation replacing an inherited virtual or abstract member.
81. **What is `base`?** — Refers to base-class members or invokes a base constructor.
82. **What is `this`?** — Refers to the current instance.
83. **What is `static`?** — A member belongs to the type rather than a particular instance.
84. **What is a property?** — A member providing controlled access to data through get/set accessors.
85. **What is an auto-property?** — A property with compiler-generated backing storage, such as `public string Name { get; set; }`.
86. **What does `new` do?** — Creates an object or hides an inherited member, depending on its usage.
87. **What is an abstract class?** — A base class that cannot be instantiated directly and may define abstract members.
88. **What is a sealed class?** — A class that cannot be inherited.
89. **Why is `string` immutable?** — Its contents cannot be changed after creation; operations produce new string values.
90. **Name common string methods.** — `Length`, `Substring`, `Replace`, `Contains`, `IndexOf`, `Trim`, `ToUpper`, `ToLower` and `Split`.

## 🟣 Unit 3 – Advanced C# (91–120)

91. **What is an interface?** — A contract specifying members that implementing types must provide, subject to language features.
92. **How is an interface implemented?** — A class or struct lists the interface after `:` and supplies required implementations.
93. **Can a class implement multiple interfaces?** — Yes.
94. **Can C# classes inherit from multiple classes?** — No; a class can inherit from one class but implement multiple interfaces.
95. **What is explicit interface implementation?** — Implementing interface members so they are accessed through the interface reference rather than directly through the class.
96. **What is a delegate?** — A type-safe reference to methods with a compatible signature.
97. **What is a multicast delegate?** — A delegate that can invoke multiple methods in its invocation list.
98. **Name built-in delegate types.** — `Action`, `Func` and `Predicate`.
99. **What is an event?** — A publisher’s notification mechanism based on delegates.
100. **What are publisher and subscriber?** — The publisher raises an event; subscribers register handlers to respond.
101. **What is event handling?** — Registering a method to execute when an event occurs.
102. **What is an exception?** — An object representing an error or unusual condition during program execution.
103. **What is exception handling?** — Managing runtime errors using mechanisms such as `try`, `catch` and `finally`.
104. **What does `try` do?** — Contains code that may throw an exception.
105. **What does `catch` do?** — Handles a matching exception thrown from the protected code.
106. **What does `finally` do?** — Runs after try/catch flow in typical cases, often for cleanup, whether or not an exception occurred.
107. **Can there be multiple catch blocks?** — Yes, ordered from more specific to more general exceptions.
108. **What is a custom exception?** — An application-defined exception class, commonly derived from `Exception`.
109. **What is `throw`?** — Throws an exception; `throw;` inside a catch rethrows the current exception preserving its stack.
110. **What is a lambda expression?** — A concise anonymous function, often written `x => x * 2`.
111. **What is LINQ?** — Language Integrated Query, a set of language/library features for querying data.
112. **What is a LINQ query?** — A query expression or method-chain operation that filters, projects, sorts or otherwise processes data.
113. **What does `Where()` do?** — Filters a sequence based on a predicate.
114. **What does `Select()` do?** — Projects each element into a new form.
115. **What does `OrderBy()` do?** — Sorts a sequence by a key.
116. **What is deferred execution in LINQ?** — Many queries execute when enumerated, not when first defined.
117. **What is a thread?** — A path of execution within a process.
118. **What is multithreading?** — Running multiple threads within one process.
119. **What is a race condition?** — The outcome depends on timing/order of concurrent operations on shared state.
120. **Why use synchronization?** — To coordinate threads and protect shared data from unsafe concurrent access.

## 🟣 Unit 4 – Generics and Collections (121–140)

121. **What are generics?** — Types and methods parameterized by types, such as `List<T>`.
122. **Advantages of generics?** — Type safety, reuse and reduced boxing/unboxing in many scenarios.
123. **What is `T`?** — A conventional generic type parameter name; it represents a type supplied by the caller.
124. **What is `List<T>`?** — A resizable, ordered collection of elements of type `T`.
125. **What is `Dictionary<TKey,TValue>`?** — A collection of key/value pairs indexed by keys.
126. **What is `Queue<T>`?** — A FIFO collection (first in, first out).
127. **What is `Stack<T>`?** — A LIFO collection (last in, first out).
128. **What is FIFO?** — First In, First Out.
129. **What is LIFO?** — Last In, First Out.
130. **What is `ArrayList`?** — An older non-generic resizable collection storing elements as `object`.
131. **What is `Hashtable`?** — An older non-generic key/value collection.
132. **Generic vs non-generic collections?** — Generic collections enforce a specified element/key/value type; non-generic ones commonly store `object`.
133. **What is boxing?** — Converting a value type to an object/interface reference representation.
134. **What is unboxing?** — Extracting a value type from a boxed object.
135. **How do you add to a List?** — `list.Add(item)`.
136. **How do you remove an item from a List?** — Use `Remove`, `RemoveAt` or other appropriate removal method.
137. **How do you iterate a collection?** — Commonly using `foreach` or a suitable loop.
138. **What is a collection?** — An object that stores and manages a group of elements.
139. **When would you use Dictionary?** — When you need key-based lookup, such as mapping an ID to a record.
140. **When would you use Queue vs Stack?** — Queue for FIFO processing; Stack for LIFO processing.

## 🟣 Unit 5 – Web Programming Concepts (141–155)

141. **What is a web application?** — Software accessed through a browser or web client over a network.
142. **What is a web server?** — Software that receives HTTP requests and serves responses or runs application logic.
143. **What is a web browser?** — Client software that requests web resources and renders content.
144. **What is HTTP?** — A protocol for communication between clients and servers.
145. **What is an HTTP request?** — A message from client to server containing method, target, headers and optionally a body.
146. **What is an HTTP response?** — A server message containing status, headers and optionally a body.
147. **Name common HTTP methods.** — GET, POST, PUT, PATCH, DELETE and HEAD.
148. **What is GET?** — A method generally used to retrieve a resource.
149. **What is POST?** — A method generally used to submit data or trigger processing.
150. **What is a status code?** — A numeric response code describing the result, such as 200, 404 or 500.
151. **What is IIS?** — Internet Information Services, Microsoft’s web server platform for Windows.
152. **What is an application pool?** — An IIS configuration boundary that hosts applications and manages worker-process settings.
153. **What is ASP.NET?** — Microsoft’s web application framework; ASP.NET Web Forms is one older model within it.
154. **What is the relationship between ASP.NET and .NET Framework?** — ASP.NET Web Forms commonly runs on .NET Framework and uses its runtime and libraries.
155. **What is client-server architecture?** — Clients request services/resources and servers process and respond.

## 🟣 Unit 6 – Designing ASP.NET Web Forms Applications (156–175)

156. **What is ASP.NET Web Forms?** — A .NET Framework web UI framework based on server controls, events and page lifecycle.
157. **What is an `.aspx` page?** — A Web Forms page containing markup and server-side control declarations.
158. **What is code-behind?** — A separate file, commonly `.aspx.cs`, containing page logic.
159. **What is a server control?** — An ASP.NET control processed on the server, commonly marked with `runat="server"`.
160. **What does `runat="server"` mean?** — The element/control is handled by the ASP.NET server-side framework.
161. **What is a postback?** — A request that submits a page back to the server, often to process server-control events.
162. **What is AutoPostBack?** — A control setting that causes a postback when a supported control’s value changes.
163. **What is the page lifecycle?** — The sequence of stages through which a Web Forms page and its controls initialize, restore state, process events, render and unload.
164. **Name common page lifecycle stages.** — PreInit, Init, InitComplete, Load, postback event handling, PreRender, SaveState, Render and Unload (details can vary).
165. **What are standard controls?** — Common UI controls such as Button, Label, TextBox and CheckBox.
166. **What are HTML controls?** — HTML elements exposed to server processing when configured with `runat="server"`.
167. **What are navigation controls?** — Controls such as Menu, TreeView and SiteMapPath that help navigate pages or site structure.
168. **What are rich controls?** — Controls with richer functionality, examples in Web Forms include Calendar and other composite controls.
169. **What are validation controls?** — Controls that check user input, such as RequiredFieldValidator, RangeValidator and RegularExpressionValidator.
170. **What is a Master Page?** — A reusable page template providing common layout for content pages.
171. **What is a ContentPlaceHolder?** — A region in a Master Page where content pages supply content.
172. **What is a Web User Control?** — A reusable UI component typically stored as an `.ascx` file.
173. **What are Themes and Skins?** — ASP.NET Web Forms features for applying consistent appearance to controls and pages.
174. **Why use validation controls?** — To provide convenient validation feedback; server-side validation and safe handling remain essential.
175. **What is the difference between a Master Page and User Control?** — Master Page defines shared page layout; a User Control encapsulates a reusable component.

## 🟣 Unit 7 – ADO.NET and Database Access (176–195)

176. **What is ADO.NET?** — The .NET Framework data-access technology for communicating with data sources.
177. **What is ADO.NET used for?** — Connecting to data sources, executing commands, reading data and managing in-memory data structures.
178. **What are ADO.NET’s two broad approaches?** — Connected access and disconnected access.
179. **What is connected architecture?** — Access where a connection remains open while data is read or operations are performed.
180. **What is disconnected architecture?** — Data is retrieved into in-memory structures and can be worked with separately from the open connection.
181. **What is a Connection object?** — Represents a connection to a database.
182. **What is a connection string?** — Configuration text describing how to connect, such as server, database and authentication options.
183. **What is `SqlConnection`?** — A SQL Server-specific ADO.NET connection object.
184. **What is `SqlCommand`?** — A command object used to execute SQL statements or stored procedures.
185. **What is `SqlDataReader`?** — A forward-only, read-only reader for efficient connected data access.
186. **What is `DataSet`?** — An in-memory data container that can hold multiple tables and relations.
187. **What is `DataTable`?** — An in-memory table consisting of columns, rows and constraints.
188. **What is `DataColumn`?** — Defines a column in a DataTable, including name and data type.
189. **What is `DataRow`?** — Represents one record/row in a DataTable.
190. **What is `DataRelation`?** — Defines a relationship between tables in a DataSet.
191. **What is `DataView`?** — A customizable view of a DataTable supporting sorting and filtering.
192. **What is `DataAdapter`?** — A bridge between a data source and in-memory data, often used to fill and update DataSets/DataTables.
193. **What is CRUD?** — Create, Read, Update and Delete operations.
194. **How can you insert data using ADO.NET?** — Execute a parameterized INSERT command, commonly with `ExecuteNonQuery()`.
195. **Why use parameterized SQL?** — It helps prevent SQL injection, handles values correctly and improves query clarity.

## 🟣 Unit 8 – State Management (196–200)

196. **What is state management?** — Maintaining information across requests, since HTTP is generally stateless.
197. **What is client-side state management?** — State stored or carried by the client, such as ViewState, cookies, hidden fields or query strings.
198. **What is ViewState?** — Web Forms page/control state stored in a hidden field and used to preserve values across postbacks.
199. **What is Session state?** — Server-side (or configured session-provider) storage of user-specific data across requests.
200. **What is the difference between ViewState, Session and Cookie?** — ViewState is page-oriented state carried in the page; Session is associated with a user session and managed server-side/provider-side; a Cookie is stored by the browser and sent with matching requests.

---

## Extra rapid-fire questions professors often ask

- **What is SQL injection?** — An attack where untrusted input changes SQL query structure; parameterized queries help prevent it.
- **What is authentication?** — Verifying who a user is.
- **What is authorization?** — Determining what an authenticated or identified user is permitted to do.
- **What is validation?** — Checking whether input meets expected rules.
- **What is debugging?** — Finding and diagnosing defects by inspecting program execution.
- **What is a breakpoint?** — A marker that pauses execution at a selected line during debugging.
- **What is step over?** — Executes the current statement without entering called method code.
- **What is step into?** — Enters a called method to inspect its execution.
- **What is step out?** — Runs until the current method returns to its caller.
- **What is deployment?** — Publishing/configuring the application so it can run in its target environment.
- **What is configuration?** — Settings that control application behaviour, such as connection strings and runtime options.
- **What is `Web.config`?** — A configuration file commonly used by ASP.NET Framework applications.
- **What is a Web API?** — An HTTP-based interface exposing application functionality or data to clients.
- **What is the difference between a Web Forms application and Web API?** — Web Forms typically renders page-oriented UI; Web API exposes HTTP endpoints, often returning data.
- **What is a stored procedure?** — A database-side routine that can execute a defined set of SQL operations.
- **What is `ExecuteNonQuery()`?** — Executes a command that generally does not return a result set and reports affected rows (for many commands).
- **What is `ExecuteScalar()`?** — Returns the first column of the first row of a result set or scalar value.
- **What is `ExecuteReader()`?** — Executes a command and returns a data reader for reading rows.
- **Why close/dispose connections?** — To release resources and return connections to pooling/management promptly.
- **What is connection pooling?** — Reuse of database connections to reduce the cost of repeatedly creating physical connections.

## Mini practical code snippets to memorize

### Hello World
```csharp
using System;
class Program
{
    static void Main()
    {
        Console.WriteLine("Hello World");
    }
}
```

### Method with `ref`
```csharp
static void Increase(ref int x)
{
    x++;
}
// int a = 5; Increase(ref a); // a becomes 6
```

### Method with `out`
```csharp
static void GetValue(out int x)
{
    x = 10;
}
```

### Class and property
```csharp
class Student
{
    public string Name { get; set; }
    public Student(string name) { Name = name; }
}
```

### Interface
```csharp
interface IPrintable
{
    void Print();
}
class Report : IPrintable
{
    public void Print() { Console.WriteLine("Report"); }
}
```

### Exception handling
```csharp
try { int x = int.Parse("abc"); }
catch (FormatException) { Console.WriteLine("Invalid format"); }
finally { Console.WriteLine("Done"); }
```

### LINQ
```csharp
int[] nums = { 1, 2, 3, 4, 5 };
var even = nums.Where(n => n % 2 == 0);
```

### Collections
```csharp
List<string> names = new List<string>();
names.Add("Asha");
foreach (var name in names) Console.WriteLine(name);
```

### Parameterized ADO.NET insert (illustrative)
```csharp
using (SqlConnection con = new SqlConnection(connectionString))
{
    con.Open();
    using (SqlCommand cmd = new SqlCommand(
        "INSERT INTO Students(Name) VALUES(@Name)", con))
    {
        cmd.Parameters.AddWithValue("@Name", name);
        cmd.ExecuteNonQuery();
    }
}
```

### Web Forms server control
```aspx
<asp:TextBox ID="txtName" runat="server" />
<asp:Button ID="btnSubmit" runat="server" Text="Submit" />
<asp:Label ID="lblMessage" runat="server" />
```

### ViewState
```csharp
ViewState["Count"] = 1;
int count = (int)ViewState["Count"];
```

---

## Tonight’s suggested revision order
1. **First 30 minutes:** CLR, .NET architecture, C# types, operators, loops, arrays, methods.
2. **Next 30 minutes:** OOP, access modifiers, inheritance, interfaces, delegates, events, exceptions.
3. **Next 20 minutes:** Generics, collections, LINQ and threads.
4. **Next 30 minutes:** ASP.NET Web Forms controls, lifecycle, postback, Master Page, validation.
5. **Next 30 minutes:** ADO.NET objects, connected/disconnected architecture, CRUD, SQL parameters.
6. **Last 10 minutes:** State management, IIS, HTTP, debugging and deployment.

**Viva tip:** For each answer, say (1) definition, (2) purpose, and (3) a tiny example or use case. If you don’t know an answer, explain the closest concept clearly rather than guessing.

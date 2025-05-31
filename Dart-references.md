
# Dart Function Features – Summary with Examples

## Anatomy of a Function
Defines structure: name, parameters, return type, and body.
```dart
int add(int a, int b) => a + b;          // 5
void greet(String name) => print('Hi $name');  // Hi Dart
```

## Omitting Return Types
Dart infers return types when omitted.
```dart
sayHi(name) => 'Hi $name!';              // Hi Alex!
doubleValue(x) { return x * 2; }         // 8
```

## Dynamic Return Types
Functions default to `dynamic` return type if unspecified.
```dart
getData() => 42;                         // 42
getData() => "Hello";                    // Hello
```

## No Return Values
Functions can return nothing using `void` or `=>`.
```dart
void logMessage() => print("Logging..."); // Logging...
showWelcome() => print("Welcome!");       // Welcome!
```

## Named Parameters
Named parameters use `{}` and improve clarity.
```dart
void greet({String name = 'Guest'}) => print('Hi $name'); // Hi Alice
void info({String title = '', int year = 0}) => print('$title - $year'); // Dart - 2024
```

## Default Value for Named Parameters
Assign default values for named parameters.
```dart
void greet({String name = 'Guest'}) => print('Hi $name'); // Hi Guest
void order({int quantity = 1}) => print('Ordered $quantity'); // Ordered 1
```

## Non-Optional Named Parameters with Defaults
Named parameters with defaults are still optional.
```dart
void show({String msg = 'Default'}) => print(msg); // Default
void stats({int age = 18}) => print('Age: $age');  // Age: 18
```

## Required Named Parameters
Use `required` keyword to make parameters mandatory.
```dart
void login({required String username}) => print('User: $username'); // User: bob
void config({required int port}) => print('Port: $port');           // Port: 8080
```

## Optionality of Required Named Parameters
Required parameters must be provided during call.
```dart
void createUser({required String name}) => print('Created: $name'); // Created: Eve
void connect({required String url}) => print('Connecting to $url'); // Connecting to api.example.com
```

## Ordering of Named Parameters
Call order doesn’t matter for named parameters.
```dart
void describe({required String a, required String b}) => print('$a then $b');
describe(b: 'second', a: 'first'); // first then second

void status({String msg = '', int code = 0}) => print('$code: $msg');
status(code: 404, msg: 'Not Found'); // 404: Not Found
```

## Positional Parameters
These are required and passed by position.
```dart
void greet(String name) => print('Hello $name'); // Hello Tom
int add(int a, int b) => a + b; print(add(3, 2)); // 5
```

## Optional Positional Parameters
Wrapped in `[]` and require default/null.
```dart
void greet([String name = 'Guest']) => print('Hi $name'); // Hi Guest
void show([String? msg]) => print(msg ?? 'No message');   // No message
```

## Mixing Various Parameter Styles
You can combine positional and named parameters.
```dart
void mixed(int id, {String? name}) => print('$id: $name'); // 1: Dart
void complex(String prefix, [int num = 0, String? suffix]) => print('$prefix-$num-${suffix ?? ''}');
complex('A', 2, 'Z'); // A-2-Z
```

## The Return Keyword
Explicitly return a value.
```dart
int square(int x) { return x * x; } // 25
String greet(String name) { return 'Hello, $name'; } // Hello, Maya
```

## Functions as First Class Citizens
Functions can be assigned to variables or passed.
```dart
void sayHi() => print('Hi!');
var f = sayHi; f(); // Hi!

int add(int a, int b) => a + b;
Function op = add; print(op(2, 3)); // 5
```

## Returning Functions from Functions
Functions can return other functions.
```dart
Function multiplier(int x) {
  return (int y) => x * y;
}
var doubleIt = multiplier(2);
print(doubleIt(4)); // 8

Function greeter(String prefix) {
  return (String name) => '$prefix $name';
}
print(greeter('Hi')('Leo')); // Hi Leo
```

## Lazy Initialization and Errors
`late` delays initialization until the variable is accessed. Accessing before assigning causes an error if not handled properly.
```dart
late String name;
name = "Dart";
print(name); // Output: Dart
```
```dart
late String language;
print(language); // Error: LateInitializationError
```

## Lazy Initialization to a Function Result
`late` variables can defer expensive computations until needed.
```dart
String compute() {
  print("Running...");
  return "Done";
}
late String result = compute();
print("Initialized"); // Output: Initialized
print(result);        // Output: Running... Done
```
```dart
late int value = (() {
  print("Calculating...");
  return 10;
})();
print("Ready");
print(value);         // Output: Calculating... 10
```

## Late Variables in Classes
Used to defer initialization in constructors or methods.
```dart
class Example {
  late String name;
  void init() {
    name = "Initialized";
  }
}
var e = Example();
e.init();
print(e.name); // Output: Initialized
```
```dart
class Lazy {
  late int count = 42;
}
print(Lazy().count); // Output: 42
```

## Late Variable Dependency
Late variables can be computed based on other class fields.
```dart
class Item {
  final int base;
  late int total = base * 2;
  Item(this.base);
}
print(Item(4).total); // Output: 8
```
```dart
class Data {
  final String name;
  late String message = 'Hi, $name';
  Data(this.name);
}
print(Data("Tom").message); // Output: Hi, Tom
```

## Multiple Assignments of Late Variables
`late` variables (not final) can be reassigned multiple times.
```dart
late String title;
title = "One";
title = "Two";
print(title); // Output: Two
```
```dart
late int counter;
counter = 5;
counter += 10;
print(counter); // Output: 15
```

## Avoiding a Common Pitfall with Late Variables
Accessing a `late` variable before it is assigned throws an error.
```dart
late String value;
print(value); // Error
```
```dart
late int num;
num = 7;
print(num); // Output: 7
```

## Initializing Late Final Variables
`late final` allows setting once, but not during declaration.
```dart
late final String id;
id = "abc123";
print(id); // Output: abc123
```
```dart
late final int x;
x = 10;
x = 20; // Error: LateInitializationError
```

## Assigning Late Variables to Non Late Variables
Late variables can be assigned to regular ones once evaluated.
```dart
late String temp = "Warm";
String status = temp;
print(status); // Output: Warm
```
```dart
late int a = 5;
int b = a * 2;
print(b); // Output: 10
```

## Avoiding Constructor Initialization of Late Variables
`late` allows skipping constructor initialization and assigning later.
```dart
class Config {
  late String apiKey;
}
var c = Config();
c.apiKey = "xyz";
print(c.apiKey); // Output: xyz
```
```dart
class Service {
  late int port;
}
final s = Service();
s.port = 8080;
print(s.port); // Output: 8080
```
***
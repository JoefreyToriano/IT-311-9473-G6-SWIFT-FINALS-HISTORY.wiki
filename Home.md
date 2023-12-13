# Subject Details
### Course Number and Name
IT 311 - Applications Development
### Class Code: 
9473
### Class Instructor: 
Sir Roderick Makil
### Class Schedule: 
Lecture | 10:30 - 11:30 AM 
Laboratory | 12:00 - 01:30 PM 
### Group Number: 
Group 6

***

![Swift Logo Image](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.bleepingcomputer.com%2Fnews%2Fapple%2Fapples-swift-becomes-top-10-programming-language-for-the-first-time%2F&psig=AOvVaw1nbISEi9oHc5M66eU8z3CM&ust=1702560704909000&source=images&cd=vfe&ved=0CBIQjRxqFwoTCOingYLDjIMDFQAAAAAdAAAAABAg)

# Welcome to Swift!
## Introduction to Swift

### What is Swift?
Swift is a robust and intuitive programming language developed by Apple for creating applications across their ecosystem, including iOS, iPadOS, macOS, watchOS, and tvOS. It combines performance with expressiveness, making it a preferred choice for developers.

### Brief History of Swift
Introduced by Apple in 2014, Swift aimed to provide a modern, safe, and efficient alternative to Objective-C. Its readability, speed, and seamless integration with existing Objective-C codebases quickly gained popularity.

### Key Features of Swift
- **Safety:** _Swift eliminates common programming errors and enhances code safety._
- **Speed:** _Designed for high performance, Swift ensures applications run efficiently._
- **Expressive Syntax:** _The language promotes clear and concise code for enhanced readability._
- **Interoperability:** _Swift works seamlessly with Objective-C, allowing smooth integration._

## Language Basics

### Variables and Constants
In Swift, you declare variables using `var` and constants using `let`. Example:
```swift
var myVariable = 42
let myConstant = "Hello, Swift!"
```

### Data Types
Swift supports various data types, including Integers, Floats, Doubles, Strings, and Booleans. Example:
```swift
let myNumber: Int = 10
let myName: String = "Swift"
```

### Control Flow
Swift provides control flow statements such as `if`, `switch`, and loops. Example:
```swift
let score = 85

if score > 90 {
    print("Excellent!")
} else if score > 75 {
    print("Good job!")
} else {
    print("Keep practicing.")
}
```

## Functions and Methods

### Functions
Declare a function using `func`. Example:
```swift
func greet(name: String) -> String {
    return "Hello, \(name)!"
}

print(greet(name: "World"))
```

### Methods
In object-oriented Swift, methods are functions associated with a particular type or instance. Example:
```swift
class Dog {
    var name: String

    init(name: String) {
        self.name = name
    }

    func bark() {
        print("\(name) says Woof!")
    }
}

let myDog = Dog(name: "Buddy")
myDog.bark()
```

These sample codes provide a glimpse into Swift's syntax and functionality across language basics, functions, and object-oriented programming.

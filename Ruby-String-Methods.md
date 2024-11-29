# Ruby String Methods

Ruby provides a comprehensive set of methods for string manipulation. This guide covers commonly used string methods with examples.

## Table of Contents

- [String Creation and Conversion](#1-string-creation-and-conversion)
- [Case Manipulation](#2-case-manipulation)
- [Query Methods](#3-query-methods)
- [Modification Methods](#4-modification-methods)
- [Splitting and Joining](#5-splitting-and-joining)
- [Padding and Alignment](#6-padding-and-alignment)
- [Character and ASCII Methods](#7-character-and-ascii-methods)
- [Advanced Operations](#8-advanced-operations)

## 1. String Creation and Conversion

### Create a New String

```ruby
str = String.new("Hello")
puts str # Output: Hello
```

### Convert Object to String

```ruby
num = 123
puts num.to_s # Output: "123"
```

## 2. Case Manipulation

### Convert to Uppercase

```ruby
puts "hello".upcase # Output: "HELLO"
```

### Convert to Lowercase

```ruby
puts "HELLO".downcase # Output: "hello"
```

### Capitalize the First Character

```ruby
puts "ruby".capitalize # Output: "Ruby"
```

### Swap Case of Each Character

```ruby
puts "HeLLo".swapcase # Output: "hEllO"
```

## 3. Query Methods

### Check if String is Empty

```ruby
puts "".empty? # Output: true
```

### Check if Substring is Included

```ruby
puts "hello".include?("ell") # Output: true
```

### Check Start and End of String

```ruby
puts "hello".start_with?("he") # Output: true
puts "hello".end_with?("lo") # Output: true
```

### Get Length of String

```ruby
puts "hello".length # Output: 5
```

### Find Index of Substring

```ruby
puts "hello".index("l") # Output: 2
```

## 4. Modification Methods

### Append Another String

```ruby
str = "Hello"
str.concat(" World")
puts str # Output: "Hello World"
```

### Replace Substrings

```ruby
puts "hello".gsub("l", "r") # Output: "herro"
puts "hello".sub("l", "r") # Output: "herlo"
```

### Remove Whitespace

```ruby
puts " hello ".strip # Output: "hello"
puts " hello ".lstrip # Output: "hello "
puts " hello ".rstrip # Output: " hello"
```

### Reverse the String

```ruby
puts "hello".reverse # Output: "olleh"
```

## 5. Splitting and Joining

### Split String into Array

```ruby
puts "a,b,c".split(",") # Output: ["a", "b", "c"]
```

### Join Array into String

```ruby
arr = ["a", "b", "c"]
puts arr.join("-") # Output: "a-b-c"
```

## 6. Padding and Alignment

### Center Align

```ruby
puts "hi".center(10, "-") # Output: "---hi----"
```

### Left and Right Align

```ruby
puts "hi".ljust(5, "\*") # Output: "hi**_"
puts "hi".rjust(5, "_") # Output: "\***hi"
```

## 7. Character and ASCII Methods

### Get ASCII Code

```ruby
puts "A".ord # Output: 65
```

### Convert ASCII Code to Character

```ruby
puts 65.chr # Output: "A"
```

## 8. Advanced Operations

### Remove Newline at the End

```ruby
puts "hello\n".chomp # Output: "hello"
```

### Remove Last Character

```ruby
puts "hello".chop # Output: "hell"
```

### Delete Specific Characters

```ruby
puts "hello".delete("l") # Output: "heo"
```

### Remove Consecutive Duplicates

```ruby
puts "hellooo".squeeze # Output: "helo"
```

This guide should give you a quick reference to Ruby's string methods. Feel free to explore more methods in the Ruby documentation!

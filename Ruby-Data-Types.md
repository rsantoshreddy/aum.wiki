# Ruby Data Types

## Table of Contents

- [Numeric Types](#numeric-types)
  - [Integer](#integer)
  - [Float](#float)
  - [Complex](#complex)
  - [Rational](#rational)
- [String](#string)
- [Symbol](#symbol)
- [Array](#array)
- [Hash](#hash)
- [Boolean](#boolean)
  - [TrueClass](#trueclass)
  - [FalseClass](#falseclass)
- [NilClass](#nilclass)
- [Range](#range)
- [Regular Expression](#regular-expression-regexp)
- [Time](#time)
- [IO](#io-inputoutput)
- [Other Specialized Types](#other-specialized-types)
- [Type Inspection](#type-inspection)

Ruby provides a rich set of data types to handle different kinds of data. Here is a list of common data types in Ruby:

## Numeric Types

### Integer

Whole numbers.

```ruby
age = 25
puts age.class # Output: Integer
```

### Float

Numbers with decimal points.

```ruby
price = 19.99
puts price.class # Output: Float
```

### Complex

Numbers with real and imaginary parts.

```ruby
complex_num = Complex(2, 3)
puts complex_num # Output: 2+3i
```

### Rational

Fractional numbers.

```ruby
rational_num = Rational(2, 3)
puts rational_num # Output: 2/3
```

## String

Represents textual data enclosed in quotes.

```ruby
greeting = "Hello, World!"
puts greeting.class # Output: String
```

## Symbol

A lightweight, immutable string-like object, often used as identifiers.

```ruby
status = :active
puts status.class # Output: Symbol
```

## Array

An ordered, indexed collection of objects.

```ruby
fruits = ["apple", "banana", "cherry"]
puts fruits.class # Output: Array
```

## Hash

A collection of key-value pairs.

```ruby
person = { name: "Alice", age: 30 }
puts person.class # Output: Hash
```

## Boolean

Represents true or false values.

### TrueClass

```ruby
is_ruby_fun = true
puts is_ruby_fun.class # Output: TrueClass
```

### FalseClass

```ruby
is_tired = false
puts is_tired.class # Output: FalseClass
```

## NilClass

Represents nil, the absence of a value.

```ruby
unknown = nil
puts unknown.class # Output: NilClass
```

## Range

Represents a sequence of values.

```ruby
range = (1..5) # Includes 1 to 5
puts range.class # Output: Range
```

## Regular Expression (RegExp)

Used for pattern matching.

```ruby
pattern = /ruby/
puts pattern.class # Output: Regexp
```

## Time

Represents date and time.

```ruby
current_time = Time.now
puts current_time.class # Output: Time
```

## IO (Input/Output)

Used for handling input and output streams.

```ruby
file = File.open("example.txt", "w")
puts file.class # Output: File
```

## Other Specialized Types

### BigDecimal

For high-precision decimal numbers.

```ruby
require 'bigdecimal'
big_num = BigDecimal("123.456789123456789")
puts big_num.class # Output: BigDecimal
```

### File

For file handling.

```ruby
file = File.new("example.txt", "w")
puts file.class # Output: File
```

## Type Inspection

Use .class to determine the type of a variable.

```ruby
value = 42
puts value.class # Output: Integer
```

These data types enable Ruby to handle various kinds of data effectively.

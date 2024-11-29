# Ruby Array Methods

## Table of Contents

- [1. Creation and Initialization](#1-creation-and-initialization)
  - [`Array.new`](#arraynew)
  - [`Array[]`](#array-create-array-with-specified-elements)
- [2. Accessing Elements](#2-accessing-elements)
  - [`[]`: Access elements by index or range](#-access-elements-by-index-or-range)
  - [`at()`: Access element at a specific index](#at-access-element-at-a-specific-index)
  - [`first` and `last`: Get the first or last element](#first-and-last-get-the-first-or-last-element)
  - [`fetch()`: Access element with error handling](#fetch-access-element-with-error-handling)
- [3. Modifying Elements](#3-modifying-elements)
  - [`<<` or `push()`: Add elements to the end](#-or-push-add-elements-to-the-end)
  - [`unshift()`: Add elements to the beginning](#unshift-add-elements-to-the-beginning)
  - [`insert()`: Insert elements at a specific position](#insert-insert-elements-at-a-specific-position)
  - [`pop()`: Remove the last element](#pop-remove-the-last-element)
  - [`shift()`: Remove the first element](#shift-remove-the-first-element)
  - [`delete()`: Remove all occurrences of a specific element](#delete-remove-all-occurrences-of-a-specific-element)
  - [`delete_at()`: Remove element at a specific index](#delete_at-remove-element-at-a-specific-index)
  - [`compact` and `compact!`: Remove nil values](#compact-and-compact-remove-nil-values)
- [4. Query Methods](#4-query-methods)
  - [`empty?()`: Check if the array is empty](#empty-check-if-the-array-is-empty)
  - [`include?()`: Check if an element exists](#include-check-if-an-element-exists)
  - [`length` or `size`: Get the number of elements](#length-or-size-get-the-number-of-elements)
  - [`count()`: Count elements](#count-count-elements)
- [5. Iteration](#5-iteration)
  - [`each()`: Iterate over elements](#each-iterate-over-elements)
  - [`each_with_index()`: Iterate with index](#each_with_index-iterate-with-index)
- [6. Transforming Elements](#6-transforming-elements)
  - [`map()` or `collect()`: Transform each element](#map-or-collect-transform-each-element)
  - [`select()` or `filter()`: Select elements matching a condition](#select-or-filter-select-elements-matching-a-condition)
  - [`reject()`: Exclude elements matching a condition](#reject-exclude-elements-matching-a-condition)
- [7. Sorting and Searching](#7-sorting-and-searching)
  - [`sort` and `sort!`: Sort the array](#sort-and-sort-sort-the-array)
  - [`reverse` and `reverse!`: Reverse the array](#reverse-and-reverse-reverse-the-array)
  - [`bsearch()`: Binary search](#bsearch-binary-search)
- [8. Set-Like Operations](#8-set-like-operations)
  - [`uniq` and `uniq!`: Remove duplicate elements](#uniq-and-uniq-remove-duplicate-elements)
  - [`&`: Intersection](#-intersection)
  - [`|`: Union](#-union)
  - [`-`: Difference](#--difference)
- [9. Splitting and Combining](#9-splitting-and-combining)
  - [`split()`: Divide array into groups](#split-divide-array-into-groups)
  - [`join()`: Combine array elements into a string](#join-combine-array-elements-into-a-string)
- [10. Advanced Methods](#10-advanced-methods)
  - [`zip()`: Combine with another array](#zip-combine-with-another-array)
  - [`flatten()`: Flatten nested arrays](#flatten-flatten-nested-arrays)
  - [`rotate()`: Rotate elements in the array](#rotate-rotate-elements-in-the-array)

Ruby provides a comprehensive set of methods to manipulate and interact with arrays. Below is a categorized list of commonly used array methods with examples.

## 1. Creation and Initialization

### `Array.new`

Creates a new array.

```ruby
arr = Array.new(3, "default")
puts arr # Output: ["default", "default", "default"]
```

### `Array[]`: Create array with specified elements

```ruby
arr = Array[1, 2, 3]
puts arr # Output: [1, 2, 3]
```

## 2. Accessing Elements

### `[]`: Access elements by index or range

```ruby
arr = [1, 2, 3, 4]
puts arr[1]     # Output: 2
puts arr[1..2]  # Output: [2, 3]
```

### `at()`: Access element at a specific index

```ruby
puts arr.at(1) # Output: 2
```

### `first` and `last`: Get the first or last element

```ruby
puts arr.first # Output: 1
puts arr.last # Output: 3
```

### `fetch()`: Access element with error handling

```ruby
puts arr.fetch(2)           # Output: 3
puts arr.fetch(5, "default") # Output: "default"
```

## 3. Modifying Elements

### `<<` or `push`: Add elements to the end

```ruby
arr = [1, 2]
arr << 3
arr.push(4)
puts arr # Output: [1, 2, 3, 4]
```

### `unshift`: Add elements to the beginning

```ruby
arr.unshift(0)
puts arr # Output: [0, 1, 2, 3, 4]
```

### `insert`: Insert elements at a specific position

```ruby
arr.insert(2, "middle")
puts arr # Output: [0, 1, "middle", 2, 3, 4]
```

### `pop`: Remove the last element

```ruby
arr.pop
puts arr # Output: [0, 1, "middle", 2, 3]
```

### `shift`: Remove the first element

```ruby
arr.shift
puts arr # Output: [1, "middle", 2, 3]
```

### `delete()`: Remove all occurrences of a specific element

```ruby
arr = [1, 2, 2, 3]
arr.delete(2)
puts arr # Output: [1, 3]
```

### `delete_at()`: Remove element at a specific index

```ruby
arr = [1, 2, 3]
arr.delete_at(1)
puts arr # Output: [1, 3]
```

### `compact` and `compact!`: Remove nil values

```ruby
arr = [1, nil, 2, nil]
puts arr.compact # Output: [1, 2]
```

## 4. Query Methods

### `empty?`: Check if the array is empty

```ruby
puts [].empty? # Output: true
```

### `include?`: Check if an element exists

```ruby
puts arr.include?("middle") # Output: true
```

### `length` or `size`: Get the number of elements

```ruby
puts arr.length # Output: 4
```

### `count()`: Count elements

```ruby
arr = [1, 2, 3]
puts arr.count       # Output: 3
puts arr.count { |x| x > 1 } # Output: 2
```

## 5. Iteration

### `each`: Iterate over elements

```ruby
arr.each { |x| puts x }
```

### `each_with_index()`: Iterate with index

```ruby
arr.each_with_index { |x, i| puts "#{i}: #{x}" }
```

## 6. Transforming Elements

### `map` or `collect`: Transform each element

```ruby
squared = arr.map { |x| x.to_s.upcase }
puts squared # Output: ["1", "MIDDLE", "2", "3"]
```

### `select` or `filter`: Select elements matching a condition

```ruby
even = arr.select { |x| x.is_a? Integer and x.even? }
puts even # Output [2]
```

### `reject`: Exclude elements matching a condition

```ruby
arr = [1, 2, 3]
non_one = arr.reject { |x| x == 1 }
puts non_one # Output: [2, 3]
```

## 7. Sorting and Searching

### `sort` and `sort!`: Sort the array

```ruby
arr = [3, 1, 2]
puts arr.sort # Output: [1, 2, 3]
```

### `reverse` and `reverse!`: Reverse the array

```ruby
puts arr.reverse # Output: [2, 1, 3]
```

### `bsearch`: Binary search

```ruby
arr = [1, 2, 3, 4]
puts arr.bsearch { |x| x > 2 } # Output: 3
```

## 8. Set-Like Operations

### `uniq` and `uniq!`: Remove duplicate elements

```ruby
arr = [1, 2, 2, 3]
puts arr.uniq # Output: [1, 2, 3]
```

### `&`: Intersection

```ruby
puts [1, 2, 3] & [2, 3, 4] # Output: [2, 3]
```

### `|`: Union

```ruby
puts [1, 2] | [2, 3] # Output: [1, 2, 3]
```

### `-`: Difference

```ruby
puts [1, 2, 3] - [2, 4] # Output: [1, 3]
```

## 9. Splitting and Combining

### `split()`: Divide array into groups

```ruby
arr = [1, 2, 3, 4]
grouped = arr.each_slice(2).to_a
puts grouped # Output: [[1, 2], [3, 4]]
```

### `join()`: Combine array elements into a string

```ruby
puts [1, 2, 3].join("-") # Output: "1-2-3"
```

## 10. Advanced Methods

### `zip()`: Combine with another array

```ruby
puts [1, 2].zip(["a", "b"]) # Output: [[1, "a"], [2, "b"]]
```

### `flatten()`: Flatten nested arrays

```ruby
arr = [1, [2, 3]]
puts arr.flatten # Output: [1, 2, 3]
```

### `rotate()`: Rotate elements in the array

```ruby
puts [1, 2, 3].rotate(1) # Output: [2, 3, 1]
```

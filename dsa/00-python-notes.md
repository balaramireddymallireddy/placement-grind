* List is a built in data structure used to store an ordered, mutable collection of items in a single variable.
a=[1,5,3,2,"a","b"] --> is a list (it can store different types of data types)

a.append(4) --> here it adds the single item at the end of the list.(to add multiple items at a time extend() is used, and index() for a specific index)

a.pop() --> here it is used to remove an element (if the index is not mentioned it removes the last element)

Slicing is used to extract a portion on list using indexes. It has 3 parameters start--> starting index(included) , 
stop--> ending index(excluded) , step--> number of positions to skip.
For example print(a[0:6:2]) --> here it starts from 0 index to 5th index(6th excluded) and skips every 2nd element.
print(a[::-1]) --> here it prints every element in the list in reverse order(-1 is the last element)

Sort with key
In python sort with key is used to sort the elements on a specific parameter.
a=[10,5,4,7,8]
a.sort() --> it sorts in ascending order 
a.sort(key=int, reverse=true --> it sorts in depending order)
in case of string in list 
names = ["Ram", "Alexander", "John", "Krishna"]
name.sort(key=len)  #--> here it sorts based on the length of string
a=[7,3,8,2,4,9]
a.sort(key=lambda x: x%2) #--> here it sorts based on 2 division where even numbers comes first and old comes after
students = [("Ram", 85), ("Ron", 70), ("Sam", 95)]
students.sort(key=lambda x: x[1]) #--> x[1] means it sorts the index 1 in the tuple and sorts the list based on the number

* List Comprehension is a concise way to create lists in python compact and easier to read than traditional loops
  (expression for value in iterable if condition)

  for example
  doubles = [x*2 for x in range(1,11)] #--> here it multiplies every number from 1 to 10 with 2 and it is in a single line
  numbers = [1,-2,3,-4,5,-6]
  positive_nums=(num for num in numbers if num >= 0)
  negative_nums=(num for num in numbers if num < 0)
  even_nums=(num for num in numbers if num % 2 == 0)
  odd_nums=(num for num in numbers if num % 2 == 1)
  grades = [85, 42, 79, 90, 56, 61, 30]
  passing_grades = [grade for grade in grades if grade >=60) #---> here it only returns the numbers greater or equal to 60

  fruits = ["apples","oranges","banana"]
  fruits_uppercase=(fruits.upper() for fruit in fruits)
  fruitschar=(fruits(0) for fruit in fruits)



A dict or dictionary stores pairs: a key and its value. Like a person name and his phone number,(country and it's capital).
a collection of {key:value} pairs ordered and changeable. No duplicates allowed

capitals = {"USA": "Washington D.C.",
"India": "New Delhi",
"China": "Beijing",
"Russia": "Moscow"}
print(capitals.get("India"))
#here get() method is used to get the value of the key "India" in the dictionary capitals
print(capitals.get("Japan"))
#here japan is not present in the dictionary capitals so it returns None
capitals.pop("China")
#here pop() method is used to remove the key "China" from the dictionary capitals
capitals. update({ "Germany": "Berlin" })
#here update() method is used to add the key "Germany" and its value "Berlin" to the dictionary capitals
capitals.clear()
#here clear() method is used to remove all the key-value pairs from the dictionary capitals

for key, value in capitals. items ():
    print(f"{key}: {value}")
#here items() method is used to get the key-value pairs of the dictionary capitals

set = collection which is unordered, unindexed. No duplicate values

utensils = {"'fork", "spoon", "knife"}
dishes = {"bowl", "plate", "cup", "knife"}
utensils.add("napkin")
#here add() method is used to add the element "napkin" to the set utensils
#utensils.clear()
dishes.update(utensils)
#here update() method is used to add the elements of the set utensils to the set dishes
#print(dishes.union(utensils))
#here union() method is used to combine the elements of the set dishes and utensils
print(dishes)
print(dishes.difference(utensils))
#here difference() method is used to get the elements that are in the set dishes but not in the set utensils
print(utensils.intersection(dishes))
#here intersection() method is used to get the elements that are common in both the sets utensils and dishes

**Lookup cost
Lookup cost is the amount of time or computational steps it takes to find and retrieve a specific piece of data structure.
set and dict has a lookup cost of O(1) where it only take one check where as in list it is O(n) which means it takes n number of checks .
Dictionaries and sets both uses hash table where as list uses dynamic array without hashing .

** GET
in python the .get() method is most commonly used dictionaries to safely retreve a value by its key without raising a keyerror if the key does not exist.
print(capitals.get("China")) # here if if the value is not fount it prints none which prevents the crashes in the program.
key required. the key you want to look up. default_value(optional)= the value to return if the key is missing if not it defaults to none.

**
In python you iterate over dictionaries using .keys() , .values() , and .items() inside a for loop
The idea

A dict holds pairs. When you loop over it, you choose what you want to get on each turn:

just the keys
just the values
both together (the pairs, called items)
Iterate Over Keys (Default)
Looping directly over a dictionary iterates through its keys by default. Using .keys() explicitly does the exact same thing.

Iterate Over Values (.values())
Use .values() when you only care about the stored data and do not need the keys.

Iterate Over Key-Value Pairs (.items())
Use .items() to unpack both the key and value at the same time in each iteration.


***collections: Counter, defaultdict, deque

Counter — Fast Frequency Counting
A dict subclass for counting hashable objects. Missing keys return 0 instead of raising a KeyError.

defaultdict — Grouping Without Key Checks
A dict subclass that automatically initializes missing keys using a factory function (like list, int, or set), removing the need for if key not in d: boilerplate.

deque — Fast Double-Ended Queue
Pronounced "deck," deque supports O(1) appends and pops from both ends—unlike a standard Python list, where pop(0) or insert(0, x) takes O(n) time because every element shifts in memory.

<img width="966" height="344" alt="Screenshot 2026-12-16 at 12 13 32 PM" src="https://github.com/user-attachments/assets/9cd66395-a4bc-4a95-8516-d0cd059a4122" />


HeapQ(min-heap only; use negative numbers for a max-heap)
Heapq module provides an implementation of the binary min-heap algorithm (also known as priority queue algorithm).python heaps operates 
directly on standard python list objects.

Min Heap(Default bahavior)
the python heapq module implements a min-heap exclusively. Because it always keeps the smallest value at index 0.
example with code
import heapq
min_heap = []
for num in [30,10,20]:
    heapq.heappush(min_heap , num)
print(min_heap[0]) ## here it prints 10 as it is the smallest number which goes to index 0

print(heapq.heappop(min_heap)) ## here it removes(pop) 10 first 
print(heapq.heappop(min_heap)) ## here it removes(pop) 20 as we already removed 10 and 20 is the new smallest in the list
*converting the existing list to min_heap
nums = [15, 42, 8, 99, 23]
min_heap = [
    x for x in nums]
heapq.heapify(min_heap)
print(heapq.heappop(min_heap)) 

Max heap(using -ve numbers)
Flip the sign on the way in, and flip it back on the way out
for num in [30, 10, 20]:
    heapq.heappush(max_heap, -num)
print(-max_heap[0])  ## here it prints 30 
print(-heapq.heappop(max_heap))  ##here it removes(pops) 30 

*converting the existing list to maxheap
nums = [15, 42, 8, 99, 23]
max_heap = [-x for x in nums]
heapq.heapify(max_heap)

largest = -heapq.heappop(max_heap)  # 99

Time and Space complexity
Time complexity --> Rate of increase in time with respect to input size

TC --> Big O notation --> O( )
example:
for i in range (1,n+1)
      print("Balaram")
Here it compares the number with n+1 and prints Balaram and returns , Every loop has 3 things happening 
so the time complexity = O(3n) ==> O(n) #where n value is the input
      
Rules 
Always calculate TC in worst case.   ## so that it guarantees the program wont perform worse than expected 
Avoid the constant values.    ## Dropping any fixed numbers that are multiplied by or added to the variable n
Avoid lower bound.   ## ignoring smaller, slower-growing terms in an equation and keeping only the single fastest growing term.

Different types of Time complexity
* Big-oh(O).        ---> Worst case  [Upper Bound]
* Theta             ---> Average case  
* Omega.            ---> Best case.  [Lower Bound]

  Example:
  for i in range (1,n+1)
       for j in range (1,n+1)
  here the time complexity = O(n^2) as I takes n times and j takes n times
  
  for i in range (1,n+1)
       for j in range (1,i+1)
  here the time complexity = n(n+1)/2 aprx  O(n^2)


*Space complexity
Space complexity --> memory space and in big-oh notation
--> Auxiliary Space + input space 
Auxiliary space means the extra space used to solve the problem
Input space means the space used to store the input
##Do not change the input unless asked
example 
list[n]
here space complexity = O(n)


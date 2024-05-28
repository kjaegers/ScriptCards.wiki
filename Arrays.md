## Intro to Arrays

An Array is a collection of string variables that are all associated with the same variable name and retrievable/settable by an index number into the array. For example, the following ScriptCards code can be used to create a simple array called Fruits that contains 4 elements:

```
--~|array;define;Fruits;Banana;Mango;Pineapple;Watermelon
```

Alternatively, an array can be created by directly assigning strings to array element references:

```
--&Fruits(0)|Banana
--&Fruits(1)|Mango
--&Fruits(2)|Pineapple
--&Fruits(3)|Watermelon
```

Functionally, these two blocks of code are identical and both results in the creation of a four element array called Fruits.

_**Array indexes start at 0**_

## Adding Elements to an Existing Array
You can use the `--&` command to add elements to an array, even if you don't know the size of the array. If you specify an index number that already exists in the array, that element will be replaced, but if you specify an index number larger than the last index in the array, the element will be added to the end of the array at the next available index. For example, `--&Fruits(9999)|Papaya` will add Papaya as element 4 of above the array, since that is the next available index number.

A more proper method, however, would be to use the length of the array to ensure that you will always use an index higher than the highest index: `--&Fruits([@Fruits()])|Papaya` functions identically, but will not break if your array already has 9999 items in it. See the Array Metadata section below for details on the `[@ArrayName()]` construct.

You can also add elements to the beginning of the array by specifying a negative index: `--&Fruits(-1)|Lemon` will insert Lemon as element 0 and push all of the exiting elements down one index, so element 1 will become Banana, 2 Mango, etc.

## Changing Array Element Values
The same syntax used to assign array elements can be used to update the element values. Let's say we previously defined the following array:

```
--&Fruits(0)|Banana
--&Fruits(1)|Mango
--&Fruits(2)|Pineapple
--&Fruits(3)|Watermelon
```

If we want to replace the value "Pineapple" (in Index position 2) with the value "Grape" we'd simply use this: `--&Fruits(2)|Grape`.

## Referencing Array Elements
When you wish to retrieve the value stored in array element, you can reference that element with the pattern `[@ArrayName(index)]`. For example: `[@Fruits(2)]` given the array defined above, will return "Pineapple" in place of the variable reference.

You can either use the index (getfirst, getnext, etc.) to traverse an array and work with the values, or you can use direct array element referencing.

```
!script {{
 --~dummy|array;pagetokens;myarray;@{selected|token_id}
 --~count|array;getcount;myarray
 --+Total:|There are [&count] graphical objects on the page
 --~testvar|array;getfirst;myarray
 --:loop|
 --+Value|[*[&testvar]:character_name]
 --~testvar|array;getnext;myarray
 --?[&testvar] -ne ArrayError|loop
 --+Loop1|Is Done!
}}
```

This example defines an array based on the tokens on the page and then loops through them, starting with a `getfirst`, displaying the character name, and using `getnext` until the result is `ArrayError`, at which point the loop exits. Here is the same routine, except it uses a For...Next loop and direct array referencing:

```
!script {{
 --~dummy|array;pagetokens;myarray;@{selected|token_id}
 --~count|array;getcount;myarray
 --+Total:|There are [&count] graphical objects on the page
 --%loopCounter|1;[&count]
   --+Value|[*[@myarray([&loopCounter])]:character_name]
 --%|
 --+Loop|Is Done!
}}
```

This line: `--+Value|[*[@myarray([&loopCounter])]:character_name]` uses `[@arrayName(index)]` format (inside a `[*characterid:attribute]` syntax) to perform the same task as running through the loop with the index.

## Array Metadata
Some additional information about arrays is available using specialized element notation:

`[@Array()]` or `[@Array(length)]` will return the number of items in the array. Note that the number returned will always be one larger than the maximum index of the array since indexes start at 0. `[@Array(maxindex)]` or `[@Array(lastindex)]` will return the index number of the last item in the array.

Note that using the length property will allow you to always add elements to the end of an array: `--&Fruits([@Fruits(length)])|Papaya` will add Papaya to the Fruits array at the end of the array.

## Traversing Arrays
The easiest method to traverse an array is to use the --% looping structure with the foreach modifier:

```
--%loop|foreach;Fruits
  --+Fruit|[&loop]
--%|
```

The code above will traverse each element in the Fruits array and print the value. It could also be written using a normal for loop and index numbers:

```
--%loop|0;[@Fruits(maxindex)]
  --+Fruit|[@Fruits([&loop])]
--%|
```

In this case the difference is that in the foreach structure, the loop variable is actually assigned the value of the element, while in the normal loop the loop variable is assigned the index number which then needs to be supplied to the `[@Array(index)]` structure to retrieve the element.

Additional information on looping is available in the `--%` loop command documentation.

## Special Array Functions

There are a number of special options for the `--~` (function) command that can be used to generate arrays based on information stored in Roll20. These are listed in the [[function table|Functions]] under the array category and include things like creating an array of all of the tokens on a page, or the entries in a repeating section on a character sheet. There are also functions to sort and otherwise manipulate the array (replacing elements, for example). Finally, there are legacy functions (such as `getfirst`, `getnext`, `getindex` and the like) that were used for traversing arrays and iterating through the elements. While these still work, the ScriptCards language has evolved to make working with arrays quite a bit simpler using loops and array referencing.

NOTE: The documentation below remains for legacy array usage. It is still supported and will still work, but is not the currently preferred method

Each array keeps track of an internal index position (starting at 0). Several commands let you manage this index:

`getindex` returns the current index value
`setindex` sets the index to the specified location in the array
`getlength` returns the number of elements in the array
`indexof` returns the index location of the specified element

Other commands let you retrieve values from the array:

`getfirst` sets the index to 0 and returns the value at that position
`getnext` advances the index by 1 and returns the new current value
`getprevious` reduces the index by 1 and returns the new current value
`getlast` sets the index to the last elements in the array and returns the new current value

If/when you hit the end of the array, you will get a return value of `ArrayError`, which can be used to detect the end of the array when looping through by index. See Referencing Array Elements below for additional information.

## Manipulating Array Elements

Several array commands deal with inserting, removing, and modifying elements:

* `add` works just like define, except that it takes an existing array and adds elements to it based on the passed parameters
* `remove` looks for items matching each passed parameter and removes them from the indicated array if they exist
* `removeat` allows you to specify an index location in the array and remove the element at that position
* `replace` searches an array for a value and replaces all occurrences of it with a new value (if found)
* `sort` sorts the elements in the array in ascending order
* `stringify` returns a string variable that includes each array element separated by the default semicolon (;) or (new in 1.6.7) the current #parameterdelimeter

## Predefined Arrays
As with string variables, there is an array created automatically by ScriptCards when a script executes if there are tokens selected in the VTT.

| Array | Value |
| --- | --- |
| SC_SelectedTokens | Array containing the Token IDs of any tokens selected by the user when the script is executed |
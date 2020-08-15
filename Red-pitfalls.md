There are pitfalls in Red, some of them being the dark side of attractive features. These features may play as a lure to attract the beginner into headacheful debugging moments...
## Shadow variables
### The lure
_(Sorry there must be a better technical name for that, I ignore it)._

In Red you can do this:
```
repeat n 10 [append [] n]
== [1 2 3 4 5 6 7 8 9 10]
```
It looks counter-intuitive as it seems that ten times, you add a value to an empty block: the last result should be a block with a single value inside: [10].
But actually Red creates the block only once when first needed (at start of the loop) and reuses it 10 times, producing the above result.

Once you know that, it's great to use as a shortcut!
### Pitfall 1
It gets complicated when you like this feature so much, that you want to use it more than once, and put it into a function:
```
list10: does [repeat n 10 [append [] n]]
```
First time you use it everything goes well, but then...
```
>> list10
== [1 2 3 4 5 6 7 8 9 10]
>> list10
== [1 2 3 4 5 6 7 8 9 10 1 2 3 4 5 6 7 8 9 10]
```
The second call to the function appended new values to the same block, instead of creating a new empty block as (I) expected!
What happened?

Obviously the "shadow variable" for that block is defined somewhere once at first execution of the function, belongs to the function and is not erased between calls. Some day maybe I'll study Red low-level code to understand why.
### Workaround 1
Well, the only way out of this is to explicitly define a variable to be set empty and then filled at each function call:
```
list10+: does [
	res: copy [] 
	repeat n 10 [append res n]
]
```
Now we can call list10+ as many times as we want, the result will always be a block of length 10.
> notice the `copy` required to avoid the problem to arise again with the `res` block being kept and extended with each call.
### Pitfall 2
That's great! But we seldom need a function to just build the block [1 2 3 4 5 6 7 8 9 10].

Suppose we now want to select all multiples of 3 between 1 and 10. We could just add a condition in the above function `list10+`, to filter such values... but:
```
>> list10-: does [
	res: copy [] 
	repeat n 10 [if n % 3 = 0 [append res n]]
]
== func [][res: copy [] repeat n 10 [if n % 3 = 0 [append res n]]]
>> list10-
== none
```
What's wrong?
### Workaround 2
So far, our functions list10 and list10+ have relied on the fact that `append` returns the list that has been modified, a loop (like `repeat`) returns the result of last operation in the loop, and a function returns the last result evaluated inside it.

That's a nice feature too... Until we forget that (in `list10-`) the last operation actually did not return the list, but `none` because condition `if n % 3 = 0` is false when n = 10.

To be sure that our function will return its result block whatever the result of last filtering condition, we need... to specify the return value at the end of it:
```
>> list10*: does [
	res: copy [] 
	repeat n 10 [if n % 3 = 0 [append res n]] 
	res
]
== func [][res: copy [] repeat n 10 [if n % 3 = 0 [append res n]] res...
>> list10*
== [3 6 9]
```
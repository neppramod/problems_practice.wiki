## Recursion on set of numbers (From CTCI 8.4) #

### Write a method to return all subsets of a set ###

   1. Create a list only once, by making index reach to size of list
   2. Recursively get the global list and loop through it and add current item to each items of the list to create a new list
   3. Add the newely created list back to global list and return to the previous caller

Here is the code

	import java.util.*;

	class PowerSet
	{
		
		static ArrayList<ArrayList<Integer>> getSubsets(ArrayList<Integer> set)
		{
			return getSubsets(set, 0);
		}
		
		static ArrayList<ArrayList<Integer>> getSubsets(ArrayList<Integer> set, int index)
		{
			ArrayList<ArrayList<Integer>> allsets;
			
			if (index == set.size()) {
                                // initialize only once
				allsets = new ArrayList<>();
				allsets.add(new ArrayList<Integer>());
			} else {
				allsets = getSubsets(set, index + 1);
				int item = set.get(index);
				
                                // collect everything in this loop and add it to global list
				ArrayList<ArrayList<Integer>> moreset = new ArrayList<>();

                                // loop through global list and add all items found in this loop to global list
				for (ArrayList<Integer> subset : allsets) {
					ArrayList<Integer> newset = new ArrayList<>();
					newset.addAll(subset);

                                        // add just one item to all variations of global list (thus combination)
                                        // Combination Order Does not Matter (Therefore, once we have a set, we move on)
					newset.add(item);
					moreset.add(newset);
				}
				
				allsets.addAll(moreset);
			}
			
			return allsets;
		}
		
		public static void main(String[] args)
		{
			ArrayList<Integer> set = new ArrayList<>(Arrays.asList(1,2,3));

			for (ArrayList<Integer> s : getSubsets(set)) {
				System.out.print(s);
			}
		}
	}

Above code prints following output.
    [][3][2][3, 2][1][3, 1][2, 1][3, 2, 1]

Lets see ho the recursion works.

1. Variables
    set = [1,2,3]
    set.size() = 3
2. The code calls 
  + `getSubsets(set, 0)`   --- a (Let's call it a)    
    Since `index = 0`, `allsets` does not get initialized. It enters the `else` part of the code.
     There `allsets =  getSubsets(set, 1)` gets executed.
  + `allsets = getSubsets(set, 1)`   --- b  
    It again gets stuck at `allsets = getSubsets(set, 2)`
  + `allsets = getSubsets(set, 2)`    --- c  
    It again gets stuck at `allsets = getSubsets(set, 3)`

3. Lets process `c`.
`getSubsets(set,3)` executes the `if` part because `set.size()` which is 3 equals to `index` which is 3 as well. The code now enters the `if` part. The variable `allsets` finally gets initialized. It is a set of set. A new empty array list of integer is added to allsets.
    `allsets = [{}]`

The `else` part of the code does not get executed (obviously), i.e., the code returns the value of `allsets = [{}]`. The code jump backs to `c` i.e., `allsets = getSubsets(set, 2) = [{}]`. In other words, the stack getSubsets(set,3) completes and pops, and the caller getSubsets(set,2) gets executed. Since `allsets` finally got a value, the rest of the code gets executed (i.e., rest of the else part).

First the item at index 2 is retrieved using `item = set.get(index)`. As you can see `index` never goes above `2`. This means the code won't throw index out of bound exception.

A new set of set of integers is created to store values for current iteration. The for loop is called next. Since `allsets` has one element, which is a blank integer array list inside allsets array list, the loop gets executed once. Inside the loop newsubset tries to add this blank value, which does not get added, but the newset is successful to add current item i.e. `3` from `item=set.get(index)`, as `index = 2`. The newset is then added to moreset (set of set), which is all addded to allsets when the loop terminates. As a result `allsets` at this point has {}, {3}. As you may also recall if you see the output of the program (above) the first two values displayed are [] and [3]. This value [ [], [3] ] gets returned to `b`.


            if (index == set.size()) {
                allsets = new ArrayList<>();
                allsets.add(new ArrayList<Integer>());
            } else {
                allsets = getSubsets(set, index + 1);  // set, 3, index = 2, allsets =[{}]
                int item = set.get(index);             // index(2) = 3

                ArrayList<ArrayList<Integer>> moreset = new ArrayList<>(); // moreset = [{}]

                for (ArrayList<Integer> subset : allsets) {        // {}
                    ArrayList<Integer> newset = new ArrayList<>();
                    newset.addAll(subset); // {}
                    newset.add(item);      // {3}
                    moreset.add(newset);   // [{3}]
                }

                allsets.addAll(moreset);   // [{}, {3}]
            }

            return allsets;


4. Lets process `b`.
  `allsets = getSubsets(set, 1)`
The code `allsets = getSubsets(set, 2)` returned `[[], [c]]`. Therefore at this point `allsets = [[], [3]]`

Rest of the code in the else part is executed. Here `item` is set to `item = set.get(1)` i.e., value `2`. Again `moreset` is initialized and the code loops through `[[], [3]]`. This time the loop executes two times i.e., one for blank list and one for the list that has `3`. For the first loop (blank), item is added i.e, [] becomes [2] and similarly for second loop item is again added i.e., [3] becomes [3,2]. Both are addded to `allsets` and returned. When returned to `a` `allsets = [[], [3], [2], [3,2]]. One thing to be clear here is that allsets keeps on adding elements, therefore the elements that were there before the loop (i.e., [] and [3]) don't get replaced. This takes us to `a`.

            if (index == set.size()) {
                allsets = new ArrayList<>();
                allsets.add(new ArrayList<Integer>());
            } else {
                allsets = getSubsets(set, index + 1);  // set, 2, index = 1, allsets =[{}, {3}]
                int item = set.get(index);             // index(1) = 2

                ArrayList<ArrayList<Integer>> moreset = new ArrayList<>(); // moreset = [{}]


                for (ArrayList<Integer> subset : allsets) { // {}, {3}
                    // 1st loop
                    // {}
                    ArrayList<Integer> newset = new ArrayList<>();
                    newset.addAll(subset); // {}
                    newset.add(item);      // {2}
                    moreset.add(newset);   // [{2}]

                    // 2nd loop
                    // {3}
                    // newset.addAll(subset) // {3}
                    // newset.add(item)      // {3,2}
                    // moreset.add(newset)   // [{2}, {3,2}]

                }

                allsets.addAll(moreset);   // [{}, {3}, {2}, {3, 2}]
            }

            return allsets;

5. Lets process `a`.

 `allsets = getSubsets(set, 0)`

Again the else part gets executed and `allsets = [[], [3], [2], [3,2]]` is what we have at the end of above recursive calls. The rest of the code is executed. This time `item = set.get(0)` which equals to `1`. `allsets` is looped 4 times and each time `1` is added to the each element i.e, [1], [3,1], [2,1], [3,2,1]. This is finally added to allsets which gives us `[[], [3], [2], [3,2], [1], [3,1], [2,1], [3,2,1]]` as the answer.

            if (index == set.size()) {
                allsets = new ArrayList<>();
                allsets.add(new ArrayList<Integer>());
            } else {
                allsets = getSubsets(set, index + 1);  // set, 1, index = 0, allsets =[{}, {3}, {2}, {3,2}]
                int item = set.get(index);             // index(0) = 1

                ArrayList<ArrayList<Integer>> moreset = new ArrayList<>(); // moreset = [{}]


                for (ArrayList<Integer> subset : allsets) { //
                    // 1st loop
                    // {}
                    ArrayList<Integer> newset = new ArrayList<>();
                    newset.addAll(subset); // {}
                    newset.add(item);      // {1}
                    moreset.add(newset);   // [{1}]

                    // 2nd loop
                    // {3}
                    // newset.addAll(subset) // {3}
                    // newset.add(item)      // {3,1}
                    // moreset.add(newset)   // [{1}, {3,1}]

                    // 3rd loop
                    // {2}
                    // newset.addAll(subset) // {2}
                    // newset.add(item)      // {2,1}
                    // moreset.add(newset)   // [{1}, {3,1}, {2,1}]

                    // 4th loop
                    // {3,2}
                    // newset.addAll(subset) // {3,2}
                    // moreset.add(item)     // {3,2,1}
                    // moreset.add(newset)   // [{1}, {3,1}, {2,1}, {3,2,1}]


                }

                allsets.addAll(moreset);   // [{}, {3}, {2}, {3, 2}, {1}, {3,1}, {2,1}, {3,2,1}]
# Recursion on set of numbers (From CTCI 8.4) #

### Write a method to return all subsets of a set ###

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
				allsets = new ArrayList<>();
				allsets.add(new ArrayList<Integer>());
			} else {
				allsets = getSubsets(set, index + 1);
				int item = set.get(index);
				
				ArrayList<ArrayList<Integer>> moreset = new ArrayList<>();

				for (ArrayList<Integer> subset : allsets) {
					ArrayList<Integer> newset = new ArrayList<>();
					newset.addAll(subset);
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
    Since `index = 0`, `allsubsets` does not get initialized. It enters the `else` part of the code.
     There `allsets =  getSubsets(set, 1)` gets executed.
  + `allsets = getSubsets(set, 1)`   --- b  
    It again gets stuck at `allsets = getSubsets(set, 2)`
  + `allsets = getSubsets(set, 2)`    --- c  
    It again gets stuck at `allsets = getSubsets(set, 3)`

3. Lets process `c`.
`getSubsets(set,3)` executes the if part because `set.size()` which is 3 equals to `index` which is 3 as well.
 
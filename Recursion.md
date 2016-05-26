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

1. Our set = `[1,2,3]`

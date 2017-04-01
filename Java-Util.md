## SortedSet
* Given n random integers print the distinct integers in sorted order

        int N = 10;
        Integer[] randomIntegers = new Integer[N];
        Random r = new Random();

        for (int i = 0; i < N; i++) {
            randomIntegers[i] = r.nextInt(100);
        }

        SortedSet<Integer> sortedSet = new TreeSet<>(Arrays.asList(randomIntegers));
        System.out.println(sortedSet);

* [Working with date and lambda](https://github.com/neppramod/problems_practice/blob/master/competitive_programming_3/01/1.2.3/05/Solution.java)

        birthDatesList = Arrays.asList(birthDates);
        birthDatesList.sort((x,y) -> compareSubInt(x, y, 8, 10));
        System.out.println(birthDatesList);

* [Binary Search] (https://github.com/neppramod/problems_practice/blob/master/competitive_programming_3/01/1.2.3/06/Solution.java)

        List<Integer> sortedList = Arrays.asList(2, 5, 7, 12, 16, 18, 25, 29, 52, 71);
        System.out.println(Collections.binarySearch(sortedList, 7));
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


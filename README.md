<div align="center">
  <h1>Algorithms &amp; Data Structures</h1>
  <p><strong>🧩 Practise coding interviews by comparing Java solutions to the same problem.</strong></p>
  <p>
    <a href="#browse-by-topic">📚 Topics</a> ·
    <a href="#start-with-one-solution">🚀 Start here</a> ·
    <a href="#contributing">🤝 Contributing</a> ·
    <a href="https://github.com/Sunagatov/AlgoExpert.io/issues">🐛 Issues</a>
  </p>
  <p>
    <a href="algorithms/main/java"><img alt="Java" src="https://img.shields.io/badge/Java-B45309?style=flat-square"></a>
    <a href="algorithms/main/java/dynamic_programming"><img alt="Algorithms" src="https://img.shields.io/badge/Algorithms-106C70?style=flat-square"></a>
  </p>
  <p>
    <a href="https://buymeacoffee.com/lucky_1uck">
      <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
    </a>
  </p>
</div>

## 🔁 Compare two approaches

| Exercise | First implementation | Alternative | Question to investigate |
| --- | --- | --- | --- |
| Fibonacci | [Recursion](algorithms/main/java/recursion/easy/FibonacciWithRecursion.java) | [Dynamic programming](algorithms/main/java/dynamic_programming/easy/FibonacciWithDynamicProgramming.java) | Which intermediate values get computed repeatedly? |
| Contains Duplicate | [Sorting](algorithms/main/java/arrays/easy/ContainsDuplicateWithSorting.java) | [Hash set](algorithms/main/java/arrays/easy/ContainsDuplicateWithHashsetLength.java) | How do the approaches trade memory for time? |

For the second exercise, try `[4, 2, 4]` and `[4, 2, 1]`. Check the Boolean result and inspect whether the original order changes.

## Browse by topic

All implementations live under [algorithms/main/java](algorithms/main/java).
Topic folders often contain difficulty subfolders and alternative solutions to
the same problem.

| Topic | Examples |
| --- | --- |
| [Arrays](algorithms/main/java/arrays) | Two Sum, Three Sum, longest consecutive sequence |
| [Strings](algorithms/main/java/string) | Anagrams, palindromes, common characters |
| [Two pointers](algorithms/main/java/two_pointers) | Container With Most Water, Sort Colors |
| [Binary trees](algorithms/main/java/binary_trees) | Invert tree, depth, equality and symmetry |
| [Linked lists](algorithms/main/java/linked_list) | Reverse list, remove duplicates, remove the nth-last node |
| [Sorting](algorithms/main/java/sorting) | Bubble, insertion, selection and partition sorting |
| [Dynamic programming](algorithms/main/java/dynamic_programming) | Fibonacci |
| [Stacks](algorithms/main/java/stack) | Valid Parentheses |

## Start with one solution

Read [Two Sum with a one-pass hash map](algorithms/main/java/arrays/easy/TwoSumWithHashMapAsOnePass.java)
for the problem statement, reasoning, complexity and example cases. Compare it
with the sorting approach in the same folder.

Use a Java JDK and an IDE, marking `algorithms/main/java` as a source root.
There is no Maven/Gradle project or shared test runner. You can compile an
individual solution directly:

```bash
javac -d out algorithms/main/java/arrays/easy/TwoSumWithHashMapAsOnePass.java
java -cp out arrays.easy.TwoSumWithHashMapAsOnePass
```

This example prints four sample cases. Entry points differ between
implementations; use the methods from your own test or driver when a solution
has no `main` method.

## Contributing

Keep solutions in the matching topic/difficulty folder. Describe the approach,
time and space complexity, and useful edge cases. When adding an alternative,
make its trade-off clear rather than replacing another approach silently.

## License and community

[MIT License](LICENSE). The collection draws on coding-interview exercises and
online problem resources; source comments link to individual problems where available.

[Discussion on Telegram](https://t.me/zufarexplainedit).

## Optimizations Completed in 2025

1. Improvements to initialization and reset logic.
2. Improved fault tolerance, enabling the system to filter out tasks and constraints related to incorrect objects.
3. Constraint back-inference:
	- Back-inference for `mustnear` constraints, using a voting mechanism to determine location choices, with additional support from `notnear` logic.
	- Back-inference for `mustin` and `mustopenclose` constraints.
	- Updating the entire environment information through constraint back-inference.
4. Solved the issue of insufficient constraint handling in problems involving single-constraint and multi-task conflicts.
5. Improvements for multi-`goto` problems, including object selection, location selection, task execution logic, and aggregated `goto` state judgment.
6. Added a checking mechanism for large objects that appear multiple times in `puton` tasks.
7. Solved issues related to tasks involving large locations by replacing fixed-size arrays with dynamic arrays and adding array boundary checks.
8. Added checks for tasks that are already completed without requiring any action.
9. Improved the perception function so that it can update:
	- objects that exist at a location,
	- and objects that should be there but are actually missing.
10. Improved the execution logic of `takeout`.
11. Added checks for incorrect small objects in `goto` tasks.
12. Designed a timer mechanism (not yet used; usage still needs refinement).

------

## Main Areas of Improvement

- Overall performance improvement of the code.
- Using more task and constraint information to logically correct and complete missing or incorrect environment information.
- Better handling of special cases.

## Further Optimizations Needed

1. Further improve fault tolerance:
	- The main goal is to correctly identify most environment information and complete all valid tasks even when the problem itself contains errors.
2. The low-level execution logic still needs refinement.
3. Resolve contradictions between `pickup` and `goto`.

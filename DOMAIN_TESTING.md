
# Task 4 – Domain Testing

## 1. Input Domain Analysis

The system accepts three positive integers: a, b and c.

| Domain | Equivalence Class | Description | Expected Result |
|---|---|---|---|
| Input validation | Positive integers | All sides are greater than zero | Valid input |
| Input validation | Zero value | At least one side equals zero | Invalid input |
| Input validation | Negative value | At least one side is negative | Invalid input |
| Input validation | Maximum integer | Values equal to Integer.MAX_VALUE | Valid input |
| Triangle existence | Valid triangle | Sum of any two sides is greater than the third side | Triangle exists |
| Triangle existence | Boundary case | Sum of two sides equals the third side | Invalid triangle |
| Triangle existence | Invalid triangle | Sum of two sides is less than the third side | Invalid triangle |
| Classification | Right-angled | a² + b² = c², where c is the longest side | RIGHT_ANGLED |
| Classification | Acute-angled | a² + b² > c², where c is the longest side | ACUTE_ANGLED |
| Classification | Obtuse-angled | a² + b² < c², where c is the longest side | OBTUSE_ANGLED |

## 2. Selected Test Values

| Test ID | a | b | c | Test Scenario | Expected Result |
|---|---:|---:|---:|---|---|
| TC01 | 3 | 4 | 5 | Right-angled triangle | RIGHT_ANGLED |
| TC02 | 5 | 12 | 13 | Second independent right-angled triangle | RIGHT_ANGLED |
| TC03 | 1288490187 | 1717986916 | 2147483645 | Large right-angled triangle | RIGHT_ANGLED |
| TC04 | 1 | 1 | 1 | Minimum valid triangle | ACUTE_ANGLED |
| TC05 | 5 | 5 | 5 | Equilateral triangle | ACUTE_ANGLED |
| TC06 | 4 | 5 | 6 | Acute-angled triangle | ACUTE_ANGLED |
| TC07 | 2 | 3 | 4 | Obtuse-angled triangle | OBTUSE_ANGLED |
| TC08 | 3 | 4 | 6 | Obtuse-angled triangle | OBTUSE_ANGLED |
| TC09 | 1 | 2 | 3 | Boundary condition | INVALID |
| TC10 | 1 | 2 | 4 | Invalid triangle | INVALID |
| TC11 | 5 | 1 | 1 | Invalid triangle | INVALID |
| TC12 | 0 | 3 | 4 | Zero value | INVALID |
| TC13 | -1 | 3 | 4 | Negative value | INVALID |
| TC14 | 3 | 0 | 4 | Zero value | INVALID |
| TC15 | 3 | 4 | -5 | Negative value | INVALID |
| TC16 | 2147483647 | 2147483647 | 2147483647 | Maximum integer values | ACUTE_ANGLED |
| TC17 | 2147483647 | 2147483646 | 2147483647 | Maximum boundary values | ACUTE_ANGLED |

## 3. Testing Techniques

1. Equivalence Partitioning
2. Boundary Value Analysis
3. Positive Testing
4. Negative Testing
5. Maximum Value Testing – checking Integer.MAX_VALUE and values close to the maximum supported integer.

## 4. Unit Test Mapping

| Unit Test Method | Test Coverage |
|---|---|
| shouldValidateInput() | Positive, zero, negative and maximum integer values |
| shouldCheckTriangleExistence() | Valid triangles, invalid triangles, boundary conditions and maximum integer values |
| shouldDetermineTriangleType() | All three triangle types, invalid inputs, large values and maximum integer values |

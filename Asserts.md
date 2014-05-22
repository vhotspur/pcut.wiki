# Available assert macros

Following macros shall be used when checking operation results. Do not use the standard `assert()` macro in the tests. First of all, it may not end the test at all and also, the printed message would not be recognized as an error but merely as a standard output.

<dl>
<dt><code>PCUT_ASSERT_EQUALS(expected, actual)</code></dt>
<dd>Generic macro for testing two values. Operator <code>==</code> must work on them.</dd>
<dt><code>PCUT_ASSERT_INT_EQUALS(expected, actual)</code></dt>
<dd>Tests that both integers are the same.</dd>
<dt><code>PCUT_ASSERT_DOUBLE_EQUALS(expected, actual, epsilon)</code></dt>
<dd>Tests that both doubles are roughly the same.</dd>
<dt><code>PCUT_ASSERT_STR_EQUALS(expected, actual)</code></dt>
<dd>Tests that both strings are the same.</dd>
<dt><code>PCUT_ASSERT_NOT_NULL(pointer)</code></dt>
<dd>Tests that given pointer is not null.</dd>
<dt><code>PCUT_ASSERT_ERRNO_VAL(expected, actual)</code></dt>
<dd>Tests that given errno-like variable has the expected value. On mismatch, <code>strerror()</code> is used to give more details.</dd>
<dt><code>PCUT_ASSERT_ERRNO(expected)</code></dt>
<dd>Tests that the <code>errno</code> variable has the expected value.</dd>
</dl>

If the assertion fails, the test is immediately terminated and informative message is printed. The message always contains source file name and line where the assertion failed and also the values that caused the failure. If the type is known, the values are directly printed, otherwise the tokens are printed literally only. The difference can be seen from the following example.

```c
PCUT_ASSERT_INT_EQUALS(42, some_computation(4, 2));
...
PCUT_ASSERT_EQUALS(42, some_computation(4, 2));
```
The output would look like this and clearly explains why it is better to explicitly specify the type.

```tap
# error: source.c:58: Expected <42> but got <24> (42 != some_computation(4, 2))
# error: source.c:74: Expected <42> but got <some_computation(4, 2)>
```

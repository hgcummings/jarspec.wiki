JarSpec's execution model is a little different to some typical unit test frameworks. It runs under JUnit, so follows the same model insofar as each class (i.e. each Specification in the case of JarSpec) is executed independently. However, within a single Specification class, the execution order is quite different.

For the sake of comparison, consider the following JUnit class:

```java
public class JUnitTest {
    public JUnitTest() { System.out.println("  constructor"); }

    @BeforeClass public static void beforeClass() { System.out.println("beforeClass"); }
    @Before public void before() { System.out.println("  before"); }
    @Test public void test1() { System.out.println("    test1"); }
    @Test public void test2() { System.out.println("    test2"); }
    @After public void after() { System.out.println("  after"); }
    @AfterClass public static void afterClass() { System.out.println("afterClass"); }
}
```

The above class produces the following output:

```
beforeClass
  constructor
  before
    test1
  after
  constructor
  before
    test2
  after
afterClass
```

Now consider the following JarSpec Specification:

```java
@RunWith(JarSpecJUnitRunner.class)
public class JarSpecSpec implements Specification {
    public JarSpecSpec() { System.out.println("constructor"); }

    @Override
    public SpecificationNode root() {
        System.out.println("root");
        return describe("Major unit", () -> {
            System.out.println("Major unit");
            return by(
                it("Top-level statement", () -> System.out.println("Top-level statement")),
                describe("Minor unit", () -> {
                    System.out.println("Minor unit");
                    return it("Nested statement", () -> System.out.println("Nested statement"));
                })
            );
        });
    }
}
```

The above class produces the following output:

```
constructor
root
Major unit
Minor unit
Top-level statement
Nested statement
```

The constructor (and `root` method) are only invoked once, then all the `describe` blocks are invoked, and finally all of the statement tests.

## Implications

### Error cases

TODO

### Isolation

TODO
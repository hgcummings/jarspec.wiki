## Concept

The fundamental building block of a JarSpec Specification is a statement about the behaviour of your application, together with an automated test for that statement. These building blocks may be grouped into larger units of behaviour. The structure is flexible, but may look something like this:

* Major unit of behaviour
  * Statement of behaviour
  * Statement of behaviour
  * Minor unit of behaviour
    * Statement of behaviour
  * Minor unit of behaviour
    * Statement of behaviour
    * Statement of behaviour

A 'unit of behaviour' may correspond to a class, or package, or method, but it doesn't have to directly correspond to any of these components of the static model visible in your code. You may, for example, wish to consider a certain set of interactions between objects at runtime to constitute a unit of behaviour. You are free to structure your Specifications in whichever way allows you to communicate most clearly.

## Implementation

Specifications must implement the `io.hgc.jarspec.Specification` interface and be annotated to run with the `io.hgc.jarspec.JarSpecJUnitRunner`:

```java
package io.hgc.jarspec.examples;

import io.hgc.jarspec.JarSpecJUnitRunner;
import io.hgc.jarspec.Specification;
import org.junit.runner.RunWith;

@RunWith(JarSpecJUnitRunner.class)
public class DocumentationSpec implements Specification {
    ...
}
```

The Specification interface requires you to implement a `root()` method that returns the parent node of the whole specification (i.e. the top-level bullet point in the outline above). This should be a description of the unit of behaviour covered by your Specification:

```java
    ...
    @Override
    public SpecificationNode root() {
        return describe("Documentation example", ...);
    }
    ...
```

This node may contain one or more statements:

```java
    ...
        return describe("Documentation example", () -> by(
            it("should demonstrate Statement nodes", () -> assertTrue(true)),
            it("should demonstrate multiple Statement nodes", () -> assertTrue(true))
        ));
    ...
```

The `by` call is optional for units containing a single child. Also, units may contain a mix of statements and other nested units:

```java
    ...
        return describe("Documentation example", () -> by(
            it("should demonstrate Statement nodes", () -> assertTrue(true)),
            it("should demonstrate multiple Statement nodes", () -> assertTrue(true)),
            describe("nested unit", () ->
                it("should demonstrate single-statement case", () -> assertTrue(true))
            )
        ));
    ...
```

For details of the `describe` and `it` methods, see the [API Docs for the Specification interface](http://hgc.io/jarspec/0.1.0/apidocs/io/hgc/jarspec/Specification.html)

### Mixins

Mixins may provide additional convenience methods for writing statements that represent common patterns of behaviour. See the [ExceptionSpec fixture](https://github.com/hgcummings/jarspec/blob/master/src/test/java/io/hgc/jarspec/fixtures/ExceptionSpec.java) for an example.
<!---
<table><tr><td><pre lang="java">
XXX
</pre></td><td><pre lang="kotlin">
XXX
</pre></td></tr></table>
-->

## Type declaration

### Variables

<table><tr><td><pre lang="java">
String foo = "bar";
final String eternalFoo = "baz";
Person p = new Person();
Student s = null;
</pre></td><td><pre lang="kotlin">
var foo = "bar"
val eternalFoo = "baz";
val p = Person()
val s: Student? = null
</pre></td></tr></table>

### Classes and more

<table><tr><td><pre lang="java">
class Person implements Comparable<Person> {
  private final String name;
  public Person(String name) {
    this.name = name;
  }
...
</pre></td><td><pre lang="kotlin">
class Person(val name: String) : Comparable<Person> {
...
</pre></td></tr></table>

### Methods and functions

<table><tr><td><pre lang="java">
public class Service {
  public void foo() {}
  public final String eternalFoo(int number) { return "hi " + number + "!"; }
}
</pre></td><td><pre lang="kotlin">
open class Service {
  open fun foo() {}
  fun eternalFoo(number: Int) = "hi"
  // or: fun eternalFoo(number: Int): String = "hi $number!"
  // or: fun eternalFoo(number: Int): String { return "hi" }
}
fun globalFunction() = 42
// as well as: val myConstant = 21
</pre></td></tr></table>

## Null Handling

<table><tr><td><pre lang="java">
Person p = someOtherMethod();
String greeting = "N/A";
if (p != null) {
  Contact c = p.getContact();
  if (c != null) {
    greeting = "Hi " + c.getSalutation() + "!"
  }
}
System.out.println(greeting);
</pre></td><td><pre lang="kotlin">
println("Hi ${someOtherMethod()?.contact?.salutation ?: "N/A"}!")
</pre></td></tr></table>

## Properties

<table><tr><td><pre lang="java">
XXX
</pre></td><td><pre lang="kotlin">
XXX
</pre></td></tr></table>

## Extension Methods

<table><tr><td><pre lang="java">
XXX
</pre></td><td><pre lang="kotlin">
XXX
</pre></td></tr></table>

## Singleton

<table><tr><td><pre lang="java">
public class Singy {
  private static final Singy INSTANCE = new Singy(); // eager singletons are easy
  public static Singy getInstance() {
    return INSTANCE;
  }
}
</pre></td><td><pre lang="kotlin">
object Singy
</pre></td></tr></table>

## Collection API

<table><tr><td><pre lang="java">
XXX
</pre></td><td><pre lang="kotlin">
XXX
</pre></td></tr></table>

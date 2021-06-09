int num = 123_456_789; // [Integer with underscore](https://docs.oracle.com/javase/8/docs/technotes/guides/language/underscores-literals.html#:~:text=In%20Java%20SE%207%20and,the%20readability%20of%20your%20code.)

float num = 12.34f; //suffix `f`

* `int, boolean, char, short, float, long` and `double` are known as primitive types
* `String` is reference type
* Primitive using `==`, reference type using `equals()`
* [Primitive vs Reference type](https://javarevisited.blogspot.com/2015/09/difference-between-primitive-and-reference-variable-java.html#ixzz3xVBhi2cr)
* // TODO heap vs stack, application performance and memory leaking

`final` 
* make a variable to be constant
* make a class cannot be overridden by subclass
* make a class inherited

left shift `<<`, right shift `>>` or `>>>`


`Immutable`

```
class Main {
    public static void main(String[] args) {
        String s = "hello";
        String t = s;
        s = "world";
        System.out.println(t); // t printed `hello`
    }
}
```

Array 
* `type`[], e.g. int[]`
* reference type, array's value could primitive type/reference type. `int[]/String[]`
* Initialization 
 
 > int[] num = new int[5];
 > int[] num = new int[] {1,2,3,4,5,6};
 > int[] num = {1,2,3,4,5};
* `.length`
```
public class Main {
    public static void main(String[] args) {
        String[] names = {"ABC", "XYZ", "zoo"};
        String s = names[1];
        names[1] = "cat";
        System.out.println(s); // print `XYZ`
    }
}
```

[Java String format](https://www.javatpoint.com/java-string-format)
> System.out.printf("%.2f\n", d); 

Java user input Scanner
>Scanner myObj = new Scanner(System.in); 

Checking reference type equal to each other, using `equals()`

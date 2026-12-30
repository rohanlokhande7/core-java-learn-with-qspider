# Types of Variable:-
**1.Based on datatype**
  1)Primitive variable
  2)Non-primitive variable

**2.Based on scope**
  1)Local variable
  2)static variable (global variable)
  3)non- static variable (global variable)


**Primitive variable**
- The variable which is created by using primitive datatype is known as primitive variable.
  ex.
  int a=10;
  char c='A';

**Non- Primitive variable**
- The variable which is created by using non- primitive datatype is known as non-primitive variable.
  ex.
    class book
    {
        book b;
    }

# Local Variable:-
- The variable which is created inside the method or inside any other block
  except class block is known as local variable.
ex.
  class demo
  {
    public static void main(String[] args)
    {
        int a; ---> local variable
    }
  }

# Rules of local variable:-
- we can't use a local variable without assigning the data.
ex.
class demo{
  public static void main(String[] args)
  {
    int a;
    System.out.println(a); // compile time error
  }
}

- we can't create two variable with the same name and with same scope.

**Ways To Concatenate String In Java**

1.Concatination Opreater (+)
2.StringBuffer Class
3.StringBuilder Class
4.String.Concat () function
                           
**Concatination Opreater (+)**

**For Example**
"Java""+""Programming" will produce "JavaProgramming".
                                                       
**StringBuffer Class**
                       
**For Example**
StringBuffer sBuffer=new StringBuffer(15);
                                          
**StringBuilder Class**
                       
**For Example**
StringBuilder sb= new StringBuilder(14);
                                         
**Difference Between Mutable and Immutable**
                                             
**Mutable Objects** have fields that cannot be changed,Immutable Objects have no fields that can be changed after the object is created.
A very simple immutable object is a object without any field.(For Example a simple compareter implementation)
                                                                                                             
class Mutable{
private int value;
public Mutable(int value)
{
this.value=value;
}
getter and setter for value
}
class Immutable
{
private final int value;
public Immutable(int value)
{
this.value=value;
}
only getter
}
 
**Immutable Objects** state cannot be altered.

**For Example String**

String str="abc"; //a object of string is created
str =str + "def"; //a new object of string is created and assign to str

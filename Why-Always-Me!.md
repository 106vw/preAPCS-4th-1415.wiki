Encapsulation is a type of class that keeps all of its methods private. To call on a method inside of the Encapsulation class you must first turn the method from private to public. Then once you make the method public you can call upon it. Here is an example:

public class Encapsulation {
private int TestScore(int a){
return int a *5;
}

}
THIS IS A SEPARATE PROGRAM
public class Calling{
public Static void main (String [] args){
System.out.println(Encapsulation.TestScore());
}
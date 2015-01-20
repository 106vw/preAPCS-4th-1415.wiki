There Are Two Main Objectives For Encapsulation:
a)To Hide Complexity.
b)To Hide Sources of Change.
But The Baseline Of The Concept Of Encapsulation Is To Make Your Program More Easy To Read,Add,Or Take Away From.
For Example:
Here Is A Program With Encapsulation:
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
ToolBox:

public class Encapsulation{
   private String StudentName;
   private String idNum;
   private int Age;
   public int getAge(){
      return Age;
   }
   public String getName(){
      return Name;
   }
   public String getIdNum(){
      return idNum;
   }
   public void setAge( int newAge){
      Age = newAge;
   }
   public void setName(String newName){
      Name = newName;
   }
   public void setIdNum( String newId){
      idNum = newId;
   }
}
This Encapsulation leads to your Main looking like this:
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Main:

public class RunEncapsulation{

   public static void main(String args[]){
      EncapTest encap = new EncapTest();
      encap.setName("James");
      encap.setAge(20);
      encap.setIdNum("12343ms");

      System.out.print("Name : " + encap.getName()+ 
                             " Age : "+ encap.getAge());
    }
}
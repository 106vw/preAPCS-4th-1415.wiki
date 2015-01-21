Making a variable private then using a method to make it public

public class Encapsulation{
    private string name;
    private int health;

    public int getHealth(){
        return health;
    }
    public String getName()
        return name;
    }
    public void setHealth(int rollhealth){
        health = rollhealth;
    }
    public void setName(String newname){
        name = newname;
    }
# Exp2
``java
import java.util.Scanner;
public class quadraticequation{
  public static void main(String[]args){
    Scanner sc=new Scanner(System.in);
    System.out.println("enter coefficient a:");
    double a=sc.nextDouble();
    System.out.println("enter coefficient b:");
    double b=sc.nextDouble();
    System.out.println("enter coefficient c:");
    double c=sc.nextDouble();
    double discriminant=b*b-4*a*c;
    if(discriminant>0){
       System.out.println("Roots are real & distinct");
       double root1=(-b + Math.sqrt(discriminant))/(2 * a);
       double root2=(-b - Math.sqrt(discriminant))/(2 * a);
       System.out.println("Root1:"+root1);
       System.out.println("Root2:"+root2);
    }else if(discriminant==0){
     System.out.println("Root are real and equal");
     double root=-b/(2*a);
     System.out.println("Root:"+root);
   }else{
    System.out.println("root are complex and imaginary");
    double realpart=-b/(2*a);
    double imaginarypart=Math.sqrt(-discriminant)/(2*a);
    System.out.println("Root1:"+realpart+"+"+imaginarypart+"i");
    System.out.println("Root2:"+realpart+"+"+imaginarypart+"i");
    }
  }
}

<img width="180" height="109" alt="Expression java" src="https://github.com/user-attachments/assets/47119c00-d679-4f66-9652-36c52e2e0ad2" />

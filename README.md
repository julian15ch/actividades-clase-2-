# actividades-clase-2-

// Online C# Editor for free
// Write, Edit and Run your C# code using C# Online Compiler

using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        Console.Write ("Ingrese  nombre ");
        string userName = Console.ReadLine();
        Console.Write ("hola " + userName);
    }
}
#-------------------------------------
using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        Console.Write ("Ingrese  su edad ");
        int age = Convert.ToInt32(Console.ReadLine());
        Console.Write  ("tienes " + age+ "años");
    }
}
#---------------------------------------
using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        Console.Write ("Ingrese su nombre ");
        string userName = Console.ReadLine();
        Console.Write ("Ingrese  su edad ");
        int age = Convert.ToInt32(Console.ReadLine());
        Console.Write ("Ingrese su direccion ");
        string direccion = Console.ReadLine();
        Console.Write ("Ingrese su email ");
        string email = Console.ReadLine();
        Console.Write  ("hola " +userName+ " revisemos tus datos\n"+
        "tienes " + age + "\nvives en: " + direccion + "\n y tu correo es: "+
        email
        );
        
    }
}
#-------------------------------
using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        double a = Math.Pow((2+4),2);
        double b = Math.Pow((4*8),3);
        double c = a/b;
        Console.Write("la solucion es :"+c);
    }
}
#-----------------------------
using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        double a = Math.Abs(-4.7);
        Console.Write(a);
    }
}
#-----------------------------------
using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        double a = Math.Round(9.999);
        Console.Write(a);
    }
}
#----------------------------------
using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        double a = Math.Pow((2+4),2);
        double b = Math.Pow((4*8),3);
        double c = a/b;
        Console.WriteLine("la solucion es :"+c);
        double d = Math.Round(c);
        Console.WriteLine("redondeado: "+d);
    }
}
#------------------------------------
using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        string txt  = "abcdefghijklmnñopqrstuvwxyz";
        Console.WriteLine("el tamaño del texto en string es:"+txt.Length);
    }
}

#-------------------------------------
using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        Console.Write ("Ingrese su nombre ");
        string userName = Console.ReadLine();
        Console.Write ("Ingrese  su edad ");
        int age = Convert.ToInt32(Console.ReadLine());
        Console.Write ("Ingrese su direccion ");
        string direccion = Console.ReadLine();
        Console.Write ("Ingrese su email ");
        string email = Console.ReadLine();
        Console.Write  ("hola " +userName+ " revisemos tus datos\n"+ "tienes " + age + "\nvives en: " + direccion + "\n y tu correo es: "+ email );
        Console.WriteLine("\nel tamaño del texto en string es:"+ 
        direccion.Length);
    }
}

#--------------------------------------------
using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        Console.Write ("Ingrese su nombre ");
        string userName = Console.ReadLine();
        Console.Write ("Ingrese  su edad ");
        int age = Convert.ToInt32(Console.ReadLine());
        Console.Write ("Ingrese su direccion ");
        string direccion = Console.ReadLine();
        Console.Write ("Ingrese su email ");
        string email = Console.ReadLine();
        Console.Write  ("hola " +userName+ " revisemos tus datos\n"+ "tienes " + age + "\nvives en: " + direccion + "\n y tu correo es: "+ email );
        Console.WriteLine("\nel tamaño del texto en string es:"+ 
        direccion.Length);
        
        Console.WriteLine(userName.ToUpper());
        Console.WriteLine(email.ToLower());
    }
}

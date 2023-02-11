The Factory Design Pattern in C# falls under the category of Creational Design Pattern. According to Gang of Four, the Factory Design Pattern states that “A factory is an object which is used for creating other objects”. In technical terms, we can say that a factory is a class with a method. That method will create and return different types of objects based on the input parameter, it received. In simple words, if we have a superclass and n number of subclasses, and based on the data provided, if we have to create and return the object of one of the subclasses, then we need to use the Factory Design Pattern in C#.

In the Factory Design pattern, we create an object without exposing the object creation logic to the client and the client will refer to the newly created object using a common interface. The basic principle behind the factory design pattern is that, at run time, we get an object of a similar type based on the parameter we pass. 
## Step1: Create the Product Interface

     `namespace FactoryDesignPattern`
     `{`
       `public interface CreditCard`
        `{`
           `string GetCardType();`
           `int GetCreditLimit();`
           `int GetAnnualCharge();`
        `}`
    `}`

## Step2: Creating Product Classes

    ` namespace FactoryDesignPattern`
     `{`
       `class MoneyBack : CreditCard`
       `{`
          `public string GetCardType()`
           `{`
              `return "MoneyBack";`
           `}`
          `public int GetCreditLimit()`
           `{`
               `return 15000;`
           `}`
         `public int GetAnnualCharge()`
          `{`
            `return 500;`
           `}`
        `}`
    `}`

     `namespace FactoryDesignPattern`
     `{`
        `public class Titanium : CreditCard`
       `{`
          `public string GetCardType()`
          `{`
              `return "Titanium Edge";`
          `}`
          `public int GetCreditLimit()`
           `{`
              `return 25000;`
           `}`
          `public int GetAnnualCharge()`
           `{`
              `return 1500;`
           `}`
       `}`
    `}`

## Step3: Creating Factory Class

     `namespace FactoryDesignPattern`
      `{`
       `class CreditCardFactory`
       `{`
           `public static CreditCard GetCreditCard(string cardType)`
           `{`
               `CreditCard cardDetails = null;`
               `if (cardType == "MoneyBack")`
               `{`
                  `cardDetails = new MoneyBack();`
               `}`
              `else if (cardType == "Titanium")`
               `{`
                  `cardDetails = new Titanium();`
               `}`
             `return cardDetails;`
           `}`
       `}`
    `}`


## Step4: Client Code

     `using System;`
     `namespace FactoryDesignPattern`
     `{`
         `class Program`
        `{`
           `static void Main(string[] args)`
            `{`
                `CreditCard cardDetails = CreditCardFactory.GetCreditCard("Platinum");`
            
            `if (cardDetails != null)`
            `{`
                `Console.WriteLine("CardType : " + cardDetails.GetCardType());`
                `Console.WriteLine("CreditLimit : " + cardDetails.GetCreditLimit());`
                `Console.WriteLine("AnnualCharge :" + cardDetails.GetAnnualCharge());`
            `}`
            `else`
            `{`
                `Console.Write("Invalid Card Type");`
            `}`
                `Console.ReadLine();`
            `}`
        `}`
    `}`
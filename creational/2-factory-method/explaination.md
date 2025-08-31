# Factory Method Design Pattern (Creational)

## Introduction

The Factory Method Design Pattern is a **Creational Design Pattern**.  
It provides an interface for creating objects in a superclass but allows subclasses to alter the type of objects that will be created.

---

### Definition (GoF)

> Defines an interface for creating an object but lets the subclasses decide which class to instantiate.  
> The Factory Method lets a class defer instantiation to subclasses.

---

## Difference from Simple Factory

- **Simple Factory:**  
  A single method decides which object to create.

- **Factory Method:**  
  The responsibility of instantiation is deferred to subclasses by defining a factory method.

> Most developers confuse the two, but they are not the same.

---

## Components

The Factory Method pattern usually consists of:

- **Product (Interface / Abstract Class):**  
  Declares the interface of objects the factory method creates.

- **Concrete Products:**  
  Implementations of the product interface.

- **Creator (Abstract Class / Interface):**  
  Declares the factory method (`makeProduct()`), which returns a product object.

- **Concrete Creators:**  
  Override the factory method to return instances of concrete products.

---

```scss
          Creator (abstract class)
          -----------------------
          + createProduct(): Product
          # makeProduct(): Product (abstract)

                      ▲
                      │
      --------------------------------
      |               |              |
MoneyBackFactory  TitaniumFactory  PlatinumFactory

```

```lua
         Product (interface)
         -------------------
         + getCardType()
         + getCreditLimit()
         + getAnnualCharge()

                   ▲
                   │
      ------------------------------
      |            |               |
   MoneyBack    Titanium        Platinum

```
---
### Example: Credit Card System

We want to design a system that provides credit card information.
We have 3 credit card types:

- MoneyBack
- Titanium
- Platinum

#### Step 1: Define the Product Interface
```java
public interface CreditCard {
    String getCardType();
    int getCreditLimit();
    int getAnnualCharge();
}
```

#### Step 2: Create Concrete Products
```java
public class MoneyBack implements CreditCard {
    @Override
    public String getCardType() { return "MoneyBack"; }

    @Override
    public int getCreditLimit() { return 15000; }

    @Override
    public int getAnnualCharge() { return 500; }
}

public class Titanium implements CreditCard {
    @Override
    public String getCardType() { return "Titanium"; }

    @Override
    public int getCreditLimit() { return 25000; }

    @Override
    public int getAnnualCharge() { return 1000; }
}

public class Platinum implements CreditCard {
    @Override
    public String getCardType() { return "Platinum"; }

    @Override
    public int getCreditLimit() { return 35000; }

    @Override
    public int getAnnualCharge() { return 2000; }
}
```

#### Step 3: Define the Creator (Abstract Factory)

```java
public abstract class CreditCardFactory {
    // Factory Method
    protected abstract CreditCard makeProduct();

    // Template Method
    public CreditCard createProduct() {
        return this.makeProduct();
    }
}

```


#### Step 4: Implement Concrete Factories

```java
public class MoneyBackFactory extends CreditCardFactory {
    @Override
    protected CreditCard makeProduct() {
        return new MoneyBack();
    }
}

public class TitaniumFactory extends CreditCardFactory {
    @Override
    protected CreditCard makeProduct() {
        return new Titanium();
    }
}

public class PlatinumFactory extends CreditCardFactory {
    @Override
    protected CreditCard makeProduct() {
        return new Platinum();
    }
}

```

#### Step 5: Client Code

```java
public class Client {
    public static void main(String[] args) {
        CreditCardFactory factory = new PlatinumFactory();
        CreditCard card = factory.createProduct();

        System.out.println("Card Type: " + card.getCardType());
        System.out.println("Credit Limit: " + card.getCreditLimit());
        System.out.println("Annual Charge: " + card.getAnnualCharge());
    }
}

```

**Output**
```yml
Card Type: Platinum
Credit Limit: 35000
Annual Charge: 2000
```
---

## Key Points

- The client code only depends on the abstract product type (e.g., `CreditCard`) and the abstract creator (e.g., `CreditCardFactory`).
- Subclasses decide which object to create.
- It promotes loose coupling and scalability.

---

## When to Use

- When a class cannot anticipate the type of objects it needs to create.
- When you want subclasses to decide what kind of objects to create.
- When you want to follow the **Open/Closed Principle (OCP)** for adding new
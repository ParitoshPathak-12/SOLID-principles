# Understanding O in SOLID
## Open/Closed Principle (OCP)

**Definition:** *Software entities should be open for extension but closed for modification.*

What does above line mean?
> It means that we should be able to add new behaviour/feature without changing the old working code.

### Simple example:
Imagine you have a payment service:

Today you support: CreditCardPayment.

Tomorrow business asks: UPIPayment, PayPalPayment, etc

> Bad design means every new payment type forces you to edit the same old PaymentService.

> Good design means you can add a new class without touching the old service.

### Bad Example (violates OCP)
```
class PaymentService {

    public void pay(String paymentType, double amount) {

        if (paymentType.equals("CREDIT_CARD")) {
            System.out.println("Paid using credit card: " + amount);
        } else if (paymentType.equals("UPI")) {
            System.out.println("Paid using UPI: " + amount);
        } else if (paymentType.equals("PAYPAL")) {
            System.out.println("Paid using PayPal: " + amount);
        }

    }

}
```

### Why is above code bad?
Because every time a new payment method comes, you must modify the PaymentService. So ***PaymentService is not closed for modification.***

### Good design
```
// create an abstraction
interface PaymentMethod {
    void pay(double amount);
}



// each payment type has its class
class CreditCardPayment implements PaymentMethod {
    public void pay(double amount) {
        System.out.println("Paid using credit card: " + amount);
    }
}

class UpiPayment implements PaymentMethod {
    public void pay(double amount) {
        System.out.println("Paid using UPI: " + amount);
    }
}

class PayPalPayment implements PaymentMethod {
    public void pay(double amount) {
        System.out.println("Paid using PayPal: " + amount);
    }
}



// Now PaymentService depends on the abstraction
class PaymentService {

    public void processPayment(
        PaymentMethod paymentMethod,
        double amount
    ) {
        paymentMethod.pay(amount);
    }
}



// Usage
public class Main {
    public static void main(String[] args) {
        PaymentService service = new PaymentService();

        service.processPayment(new CreditCardPayment(), 1000);
        service.processPayment(new UpiPayment(), 500);
    }
}
```

#### Above approach has a lot of benefits:
Now if we want to add WALLET Payment method, we can simply create a class and implement the interface PaymentMethod (like below):
```
class WalletPayment implements PaymentMethod {
    public void pay(double amount) {
        System.out.println("Paid using wallet: " + amount);
    }
}
```

### Note: When adding a new payment method (WALLET), we did not even touch the PaymentService class.

### Important Point:
OCP does not mean:
> Never modify existing code.

It means:
> Avoid modifying stable, tested code every time a new variation is added. This is the whole point of OCP - to avoid modifying the already tested/working code. Because everytime we modify a code, we need to modify the testing logic as well, which becomes double work.
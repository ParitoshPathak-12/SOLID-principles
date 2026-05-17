# Understanding S in SOLID
## Single Responsibility Principle

**Definition:** *A class should have only one reason to change.*

Let's consider an analogy to understand this:

> Imagine in an Airline Company there is only one person who does:
* Booking Tickets
* Sending Emails
* Handling Payments
* Generating Reports

Now if any of the steps changes (ex: payment logic changes), that one person is affected. *That person is affected on any change in any of the above steps*. So, this is considered as a bad design.

> In programming, suppose the code in a class always changes for any logic change in any part of the application, this is a very bad design. A class should have only one responsibility and should change when the logic related to that responsibility changes.

### Important Note:
SRP does not mean:

* One method per class
* Small class

It means:

* One reason to change

## Bad Code Example (SRP violation)
```
class UserService {
    public void createUser() {
        validateUser(user);

        saveToDatabase(user);

        sendEmail(user);

        log("user created");
    }

    private void validateUser(User user) {}
    private void saveToDatabase(User user) {}
    private void sendEmail(User user) {}
    private void log(String message) { }
}
```

### Why above code is bad?
Because this class has multiple reasons to change. It is handling four different concerns

Many people might argue that above class is handling only one responsibility (creating an user from scratch). But this is not a good design for many reasons. We can extract sendEmail() logic into a separate class and it can be used from anywhere. We can extract the logic for DB interaction and it can be used from anywhere, etc.

## Good Design (SRP applied)
```
class UserService {
    private UserValidator validator;
    private UserRepository repository;
    private EmailService emailService;

    public void createUser(User user) {
        validator.validate(user);
        repository.save(user);
        emailService.sendWelcomeEmail(user);
    }
}

class UserValidator {
    public void validate(User user) {}
}

class UserRepository {
    public void save(User user) {}
}

class EmailService {
    public void sendWelcomeEmail(User user) {}
}
```

### Now what improved?
Each class has one reason to change. Suppose the sending email logic has to be updated, then we need to make change in EmailService only and not even touch any other classes.

## Cohesion (SRP is about cohesion)
Definition: The degree to which various parts of a component are related. In simple terms, how closely related are the methods in a class.

#### Example of low cohesion (bad design):
```
class Utility {
    void sendEmail() {}
    void calculateTax() {}
    void connectDB() {}
}
```
#### Example of high cohesion (good design):
```
class EmailService {
    void formatEmail() {}
    void sendEmail() {}
}
```
> *Higher cohesion helps attain better adherence to the Single Responsibility Principle.*

## Coupling
Coupling is defined as the level of inter-dependency between various components. Tight coupling is considered bad because if two components are tightly coupled then change in one will force change in the other as well.

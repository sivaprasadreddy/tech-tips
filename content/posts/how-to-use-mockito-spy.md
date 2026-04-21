---
title: "Mastering Mockito Spy: Partial Mocks, Real Interactions, and Safe Stubbing in Java"
author: Siva
images: ["https://images.example.com/blog/mockito-spy/header.png"]
type: post
draft: false
date: "2026-04-21T19:05:05+05:30"
url: "/how-to-use-mockito-spy"
toc: true
categories: ["Java", "Mockito", "Testing"]
tags: ["Java", "Unit Testing", "Mockito", "TDD", "Mocking", "JUnit 5", "Spy", "Test Doubles"]
---


# Mastering Mockito Spy: Partial Mocks, Real Interactions, and Safe Stubbing in Java

Write tests that interact with real code without losing control.
Learn how to partially mock behavior while keeping real logic intact.
Avoid the classic pitfalls that cause flaky, slow, or brittle tests with spies.

Mockito Spies let you call real code and override only what you need. That makes them invaluable when you’re refactoring legacy systems, testing tricky edge cases, or observing side effects without reinventing large test doubles.

In this guide, you’ll learn when to use a spy instead of a mock, how to create spies safely, how to stub them without executing real code accidentally, and how to verify interactions effectively. We’ll also cover advanced tips for Spring Boot, final classes, and common anti-patterns—all with practical examples.

## Understanding Mockito Spies and When to Use Them
A Mockito spy is a partial mock: by default, it calls the real methods of the wrapped object unless you explicitly stub a method. That makes spies perfect when you want to preserve most of an object’s behavior but tweak or observe a specific part. For example, you can let a repository return real in-memory data while faking a network call or disabling a heavy operation.

Unlike mocks (which have no behavior until you stub them), spies begin with real behavior. You can verify calls, capture arguments, and selectively override methods. This combination is powerful—but it also invites gotchas if you accidentally call real logic while stubbing. We’ll address that shortly.

Use a spy when:
- You need the real behavior of most methods but want to override a few selectively.
- You’re dealing with hard-to-test legacy code that resists pure dependency inversion.
- You want to observe side effects (like state changes) while controlling external dependencies.

```java
// Example: Spying a simple class to preserve most behavior while verifying interactions
import static org.mockito.Mockito.*;
import static org.junit.jupiter.api.Assertions.*;

class Calculator {
    int add(int a, int b) { return a + b; }
    int multiply(int a, int b) { return a * b; }
}

public class CalculatorSpyTest {
    @org.junit.jupiter.api.Test
    void spy_callsRealMethodUnlessStubbed() {
        Calculator real = new Calculator();
        Calculator spy = spy(real); // wraps real instance

        int result = spy.add(2, 3); // calls real add

        assertEquals(5, result);
        verify(spy).add(2, 3); // verification works as usual
        verify(spy, never()).multiply(anyInt(), anyInt());
    }
}
```

## Creating Spies: Patterns, Annotations, and Test Setup
The simplest way to create a spy is spy(realInstance). This wraps an existing object. You can also create a spy using spy(Class<T>), which calls the default constructor and then wraps the object. If the class has a heavy default constructor, prefer wrapping a prebuilt instance. For advanced scenarios, you can create a mock that calls real methods by default using withSettings().defaultAnswer(CALLS_REAL_METHODS), which behaves like a spy without requiring a backing instance.

When using JUnit 5, annotations simplify setup. @Spy creates a spy for the field, and @InjectMocks injects the spy into the class under test. Use @ExtendWith(MockitoExtension.class) to initialize annotations, or use MockitoAnnotations.openMocks(this) in a @BeforeEach. Prefer the extension for clarity and automatic cleanup.

Here are the common creation patterns:

- spy(object): Wrap an existing instance. Best for preserving state.
- spy(Class): Create via default constructor, then wrap. Useful for simple types.
- mock(Class, withSettings().defaultAnswer(CALLS_REAL_METHODS)): A mock that behaves like a spy; helpful when you want fine-grained settings.

Example with JUnit 5 annotations:

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.Spy;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.mockito.Mockito.*;
import static org.junit.jupiter.api.Assertions.*;

class DiscountCalculator {
    double base(double price) { return price; }
    double surcharge(double price) { return price * 0.05; }
    double finalPrice(double price) { return base(price) + surcharge(price); }
}

class CheckoutService {
    private final DiscountCalculator calculator;
    CheckoutService(DiscountCalculator calculator) { this.calculator = calculator; }
    double checkout(double price) { return calculator.finalPrice(price); }
}

@ExtendWith(MockitoExtension.class)
class CheckoutServiceTest {
    @Spy // real methods by default
    DiscountCalculator calculator;

    @InjectMocks
    CheckoutService service; // calculator is injected here

    @Test
    void usesRealFinalPriceButAllowsPartialOverride() {
        // Override just the surcharge logic
        doReturn(0.0).when(calculator).surcharge(100.0);

        double price = service.checkout(100.0);
        assertEquals(100.0, price); // base + overridden surcharge

        // Verify real pathway still used
        verify(calculator).finalPrice(100.0);
        verify(calculator).base(100.0);
        verify(calculator).surcharge(100.0);
    }
}
```

- Point 1: spy(object) preserves object identity and state; changes in the spy reflect on the original instance.
- Point 2: Annotations (@Spy, @InjectMocks) reduce boilerplate and promote readable, maintainable tests.
- Point 3: CALLS_REAL_METHODS is a powerful alternative when you don’t want to (or can’t) provide an instance.

## Stubbing Spies Safely: doReturn, doThrow, and doAnswer
The most common spy pitfall is accidentally executing real code while stubbing. When you write when(spy.method()).thenReturn(...), Mockito evaluates spy.method() immediately—calling the real method. If that method has side effects or throws exceptions, your test can misbehave before stubbing takes effect.

To avoid this, use the doReturn/when (or doThrow/doAnswer) syntax for spies. This form does not call the real method when setting up stubbing. It’s the safest way to override behavior on a spy.

Key rules:
1. Prefer doReturn(...).when(spy).method(args) for "getter-like" behavior.
2. Use doThrow for exceptions without invoking real code.
3. Use doAnswer for dynamic responses based on invocation arguments or state.

```java
// Safe stubbing on spies: doReturn, doThrow, doAnswer
import static org.mockito.Mockito.*;
import static org.junit.jupiter.api.Assertions.*;

class BankAccount {
    private int balance = 0;
    void deposit(int amount) { balance += amount; }
    void withdraw(int amount) {
        if (amount > balance) throw new IllegalStateException("Insufficient funds");
        balance -= amount;
    }
    int getBalance() { return balance; }
}

public class BankAccountSpyTest {
    @org.junit.jupiter.api.Test
    void doReturn_preventsRealInvocationOnSetup() {
        BankAccount real = new BankAccount();
        BankAccount spy = spy(real);

        // BAD: would call real getBalance() during stubbing
        // when(spy.getBalance()).thenReturn(999);

        // GOOD: does not call the real method at setup time
        doReturn(999).when(spy).getBalance();

        // Real code still works unless stubbed
        spy.deposit(100);
        assertEquals(999, spy.getBalance()); // overridden by stubbing
    }

    @org.junit.jupiter.api.Test
    void doThrow_and_doAnswer_with_spies() {
        BankAccount real = new BankAccount();
        real.deposit(50);
        BankAccount spy = spy(real);

        // Prevent real exception on setup; throw only when invoked
        doThrow(new IllegalStateException("Blocked for testing"))
            .when(spy).withdraw(1000);

        assertThrows(IllegalStateException.class, () -> spy.withdraw(1000));

        // Custom logic via doAnswer
        doAnswer(invocation -> {
            int amount = invocation.getArgument(0, Integer.class);
            // Double-withdraw in tests to simulate a bug or special path
            invocation.callRealMethod(); // preserve one real effect
            if (amount <= spy.getBalance()) {
                invocation.callRealMethod(); // invoke again conditionally
            }
            return null;
        }).when(spy).withdraw(10);

        spy.deposit(30); // balance now 80
        spy.withdraw(10); // custom double-withdraw if possible
        assertTrue(spy.getBalance() <= 60); // observed side effect
    }
}
```

- Point 1: doReturn/when avoids real method execution during stubbing; essential for spies.
- Point 2: doThrow is ideal for simulating error paths without triggering real logic.
- Point 3: doAnswer enables rich, context-aware behavior—use sparingly to keep tests readable.

## Verifying with Spies: Times, Order, and Capturing Arguments
Verifying spies works like verifying mocks—but you get the bonus of real logic running unless stubbed. You can use times(n), never(), atLeastOnce(), inOrder(), and ArgumentCaptor. Since spies call real code by default, verification confirms both interaction and behavior, making your tests more expressive.

Use inOrder when call sequence matters (e.g., you must validate that validate() occurs before save()). Use ArgumentCaptor to assert computed values or transformed arguments. Combine with verifyNoMoreInteractions to guard against unintended side effects.

Best practices for verification with spies:
- Verify the minimal interactions that express behavior—avoid over-specification.
- Prefer verifying externally observable outcomes (state/return values) first, then interactions.
- Use captors to assert on derived values rather than replicating logic in assertions.

```java
// Verifying order, counts, and capturing arguments on spies
import static org.mockito.Mockito.*;
import static org.junit.jupiter.api.Assertions.*;
import org.mockito.ArgumentCaptor;

class OrderRepository {
    void save(String orderId, double total) { /* persist */ }
}

class TaxService {
    double tax(double subtotal) { return subtotal * 0.1; }
}

class Checkout {
    private final TaxService taxService;
    private final OrderRepository repo;
    Checkout(TaxService taxService, OrderRepository repo) {
        this.taxService = taxService; this.repo = repo;
    }
    void place(String orderId, double subtotal) {
        double total = subtotal + taxService.tax(subtotal);
        repo.save(orderId, total);
    }
}

public class CheckoutSpyTest {
    @org.junit.jupiter.api.Test
    void verify_order_and_capture_with_spy() {
        TaxService realTax = new TaxService();
        TaxService taxSpy = spy(realTax);
        OrderRepository repoSpy = spy(new OrderRepository());

        Checkout checkout = new Checkout(taxSpy, repoSpy);
        checkout.place("A-1", 200.0);

        // Order of interactions
        InOrder inOrder = inOrder(taxSpy, repoSpy);
        inOrder.verify(taxSpy).tax(200.0);
        ArgumentCaptor<Double> totalCaptor = ArgumentCaptor.forClass(Double.class);
        inOrder.verify(repoSpy).save(eq("A-1"), totalCaptor.capture());

        // Business assertion via captured value
        double total = totalCaptor.getValue();
        assertEquals(220.0, total, 0.0001);

        // Guard against extra, unintended calls
        verifyNoMoreInteractions(taxSpy, repoSpy);
    }
}
```

- Point 1: inOrder ensures critical sequences are enforced by tests.
- Point 2: ArgumentCaptor provides strong, readable assertions on computed values.
- Point 3: verifyNoMoreInteractions helps detect accidental side effects in refactors.

## Advanced Topics: Spring, Final Classes, and Safety Guidelines
In Spring Boot tests, @SpyBean lets you replace a bean in the application context with a spy, while leaving the rest of the wiring untouched. This is ideal for observing or overriding part of a production bean during slice tests or integration-like tests. Use it sparingly to avoid coupling tests to internal wiring.

Mockito can spy on final classes and methods when the inline mock maker is enabled. Add the mockito-inline dependency (for Mockito 4/5) to support this feature. Once enabled, spies can wrap final types just like any other. Be aware that spying on JDK classes or very low-level final types may still be brittle.

Follow these practical guidelines to keep spy-based tests fast, clear, and robust:
- Prefer mocks by default. Use spies when you explicitly want real behavior.
- Never use when(spy.method())... on methods that can throw or perform I/O; use doReturn/doThrow/doAnswer.
- Keep spies scoped to a small surface area; don’t spy on large, complex objects without need.
- Don’t use spies to paper over poor design. Consider refactoring to inject dependencies or use ports/adapters.
- Watch out for stateful side effects. Spies preserve state—reset or rebuild them per test method.

Spring Boot example with @SpyBean:

```java
// Spring Boot @SpyBean example
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.mock.mockito.SpyBean;
import org.junit.jupiter.api.Test;
import static org.mockito.Mockito.*;
import static org.assertj.core.api.Assertions.*;

@SpringBootTest
class InvoiceFlowTest {
    @SpyBean
    TaxService taxService; // real bean spied in the context

    @SpyBean
    OrderRepository orderRepository; // spy to observe persistence call

    @Test
    void endToEnd_usesRealBeans_but_overrides_tax_for_edge_case() {
        // Avoid real heavy calculation for a specific subtotal
        doReturn(0.0).when(taxService).tax(0.0);

        // Imagine a flow triggers place("Z-0", 0.0) under the hood
        // ... call your controller/use case here ...

        // Verify that save was called even with zero subtotal
        verify(orderRepository, atLeastOnce()).save(eq("Z-0"), anyDouble());
    }
}
```

Enabling spies for final classes (Gradle):

```java
// build.gradle
dependencies {
    testImplementation "org.mockito:mockito-junit-jupiter:5.11.0" // or latest
    testImplementation "org.mockito:mockito-inline:5.2.0" // enables final class mocking/spying
}
```

Or Maven:

```java
<!-- pom.xml -->
<dependencies>
  <dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-junit-jupiter</artifactId>
    <version>5.11.0</version>
    <scope>test</scope>
  </dependency>
  <dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-inline</artifactId>
    <version>5.2.0</version>
    <scope>test</scope>
  </dependency>
</dependencies>
```

Additional safety and performance tips:
- Isolate I/O: Don’t let spies hit databases, networks, or the filesystem during unit tests. Stub those methods.
- Use timeouts carefully: If a real method sleeps or retries, your test may stall—override that behavior on the spy.
- Be explicit in names: Name tests to signal that real behavior is expected (e.g., callsRealMethodByDefault_whenUnstubbed).
- Prefer minimal duplication: Use helper methods to build spies with consistent, safe defaults.
- Consider Testcontainers/integration tests for real I/O paths; keep spies focused on logic-level tests.

## Conclusion
Mockito spies offer a sweet spot between pure mocks and full integration tests: they let you keep real behavior where it helps clarity while giving you the control to override risky or heavy methods. By using doReturn/doThrow/doAnswer for stubbing, verifying the right interactions, and following safety guidelines, you’ll write tests that are expressive, robust, and fast.

Try the examples in your project today: convert one over-mocked test to a spy-backed test and observe how it clarifies intent. Share your experience, ask questions, or suggest scenarios you want covered next—let’s refine our testing craft together.

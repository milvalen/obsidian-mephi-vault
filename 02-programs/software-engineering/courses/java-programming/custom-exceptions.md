---
title: Custom Exceptions
type: lecture
status: draft
program: software-engineering
course: Java Programming
created: 2026-11-30
updated: 2026-11-30
---
# Custom Exceptions

[Java Programming](java-programming.md) · [Java NIO](nio.md) · [Java Stack Traces](stack-traces.md) · [Home](../../../../README.md)

## Context and evidence

The owner supplied the lesson text on 2026-11-30. Its author and public URL are unknown.

The agent used OpenJDK 17.0.20.1 to check a custom checked exception with an I/O exception as its cause. The handler read both messages. Execution continued after the catch block. Removing the throws clause caused a compiler error.

## Skills for assessed work

- Use `throw` to pass an exception to a handler.
- Catch a checked exception or declare it with `throws`.
- Add a custom exception type when the caller needs to identify a specific failure.
- Pass the original exception to the constructor when you add context to a failure.

## Source corrections

| Source statement | Correction |
| --- | --- |
| Override `getMessage()` to supply a message. | Pass the message to `super(message)` or `super(message, cause)`. The inherited method returns it. |
| An exception stops the application. | An exception interrupts the current path of execution. A matching catch block can handle it and let execution continue. |
| The file conversion example puts details from the original error in the message. | Use `super(message, cause)` to keep the original exception and its stack trace. A message alone keeps only the text. |

## Recall questions

1. What is the difference between `throw` and `throws`?
2. What changes for callers if a custom exception extends `RuntimeException`?
3. How do you get the original cause after a method wraps an exception?

## Materials

1. Watch [Java Custom Exceptions Tutorial](https://www.youtube.com/watch?v=OIozDnGYqIU).
2. Complete [Calculator Conundrum](https://exercism.org/tracks/java/exercises/calculator-conundrum). An Exercism account is required.

## Reference

- [Java Language Specification, Java SE 17, Chapter 11](https://docs.oracle.com/javase/specs/jls/se17/html/jls-11.html)

## Owner attempts

- Calculator Conundrum (Java), submitted in chat on 2026-11-30. The solution uses a switch statement and keeps the original arithmetic exception as the cause of the custom exception.
- Agent check on Java 17. All 10 official Exercism tests passed locally.

## Return and exception order

The owner supplied follow-up examples on 2026-11-30.

- A return from `try` or `catch` runs `finally` before the method returns. If `finally` returns a value, that value replaces the pending return value.
- If `finally` throws, that exception replaces the pending exception. A plain `finally` block does not add the earlier exception as a cause or a suppressed exception.
- A successful call to `System.exit()` starts JVM shutdown without running the enclosing `finally` block.
- Java runs the first matching handler for an exception. Put `FileNotFoundException` before its superclass `IOException`.

Java 17 checks returned `3` from `finally`, caught the exception from `finally` with zero suppressed exceptions, and observed no output from the enclosing `finally` after a successful exit.

[Java Language Specification, section 14.20.2](https://docs.oracle.com/javase/specs/jls/se17/html/jls-14.html#jls-14.20.2)

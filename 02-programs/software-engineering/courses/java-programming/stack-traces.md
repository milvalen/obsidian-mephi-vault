---
title: Java Stack Traces
type: lecture
status: draft
program: software-engineering
course: Java Programming
created: 2026-11-30
updated: 2026-11-30
---
# Java Stack Traces

[Java Programming](java-programming.md) · [Custom Exceptions](custom-exceptions.md) · [Home](../../../../README.md)

## Context and evidence

The owner supplied the lesson text. Its author and public URL are unknown.

In a Java 17 check, code wrapped a `NumberFormatException` in an `IllegalStateException`. The handler printed the trace to standard error. The trace showed the cause and omitted frames shared with the outer exception. The program continued after the handler.

## Skills for assessed work

1. Read the exception type and message.
2. Read frames from the most recent call to earlier calls. Find the first frame from your application.
3. Follow each `Caused by:` entry. Inspect the input or state at the relevant line.

## Source corrections

| Source claim | Correction |
| --- | --- |
| Printing the trace captures the stack. | A standard throwable captures stack information when its constructor calls `fillInStackTrace()`. Printing uses stored information. |
| Start the debugger to inspect a trace. | For an existing trace, use **Code → Analyze Stack Trace or Thread Dump** in IntelliJ IDEA. |

## Recall questions

1. What does `... 8 more` mean under `Caused by:`?
2. Which frame do you inspect when the first frame belongs to a library?
3. When does a thread dump help diagnose a hang?

## References

- [Throwable, Java SE 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Throwable.html)
- [Analyze external stack traces, IntelliJ IDEA](https://www.jetbrains.com/help/idea/analyzing-external-stacktraces.html)

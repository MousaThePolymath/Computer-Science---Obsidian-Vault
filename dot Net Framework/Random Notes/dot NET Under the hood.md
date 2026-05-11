# Common Language Runtime (CLR)
- At its core, the .NET Framework is built on the CLR, which provides the runtime environment and core services necessary for running applications. Everything else, such as libraries and tools, is layered on top of the CLR.
- Handles memory allocation and deallocation, ensuring efficient memory usage. Prevents memory leaks by reclaiming unused objects.
- Converts Intermediate Language (IL) code into native machine code using the Just-In-Time (JIT) compiler.
- Achieved through a shared type system and the use of Common Intermediate Language (CIL).

# Base Class Library (BCL)
- The BCL provides APIs that the CLR relies on for many low-level and high-level operations.
- It serves as the backbone for more specialized libraries, such as ASP.NET, Windows Forms, and WPF.
- All .NET-supported languages use the BCL, ensuring interoperability and consistency.
- CLR: Manages runtime execution (memory, threads, type safety, etc.). 
- BCL: Provides reusable building blocks and APIs to simplify application development.
- Together, the CLR and BCL form the core foundation of the .NET Framework, making them the first and second main components.

# Framework Class Library (FCL)
- The third big main component that the .NET Framework is built on is the Framework Class Library (FCL).
- The FCL is an extension of the Base Class Library (BCL). It encompasses the BCL while adding a wide range of libraries and APIs for building specialized applications, such as desktop, web, and database driven systems. It provides higher-level functionality and is designed to cater to diverse application domains.
- CLR (1st Component): Manages execution and runtime services. 2. BCL (2nd Component): Provides foundational APIs and reusable data types. 3. FCL (3rd Component): Extends the BCL with higher-level libraries for application development.

# Common Type System (CTS)
- The fourth big main component that the .NET Framework is built on is the Common Type System (CTS).  
- The CTS defines the rules and specifications for declaring, using, and managing types in the .NET Framework. It ensures that all .NET-supported languages can interoperate seamlessly by adhering to a consistent type system.
- CTS Supports inheritance, encapsulation, and polymorphism across all .NET languages.
- Types managed by the CTS are tracked and cleaned up automatically by the Common Language Runtime (CLR).
- CTS Acts as the foundation for language interoperability in the .NET Framework. Provides a shared understanding of types and rules for all .NET-supported languages. Works with the Common Language Specification (CLS) to ensure compatibility among languages (e.g., C#, VB.NET, F#).
- The CTS is crucial because it standardizes type definitions and interactions across all .NET languages. Without the CTS, the seamless integration of multiple languages and their shared use of libraries in the .NET Framework wouldn't be possible. This makes it the fourth foundational pillar of the .NET Framework.

# Common Language Specification (CLS)

- The CLS is a set of rules and guidelines that define the subset of features and conventions that all .NET languages must follow to achieve language interoperability. It ensures that code written in one .NET language (e.g., C#, VB.NET, F#) can be used by other .NET languages seamlessly.
- The CLS ensures that libraries and components written in one .NET language can be used in another without compatibility issues. For example, a C# class library can be consumed by a VB.NET application.
- <mark style="background: #FFF3A3A6;">The CLS is a restricted subset of the Common Type System (CTS).</mark> Only includes features that are common and supported across all .NET languages.
- Built on Top of CTS: While the CTS defines the full set of types and rules, the CLS narrows it down to a subset that ensures compatibility. Guides Multi-Language Projects: CLS compliance is essential for projects where multiple .NET languages are involved.
- The CLS is essential for creating reusable and language-agnostic components in the .NET Framework. It ensures that developers can work across multiple languages in the same ecosystem, making it the fifth foundational pillar of the .NET Framework.

---
more will be found at [[dot Net Framework/Random Notes/Random Notes_attachments/dot NET Under the hood/ChatGPT Investigation on big 9 Pillars of .Net.pdf]]
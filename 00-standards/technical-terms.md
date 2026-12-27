# Technical terms

[Study note standard](documentation-standard.md) · [Home](../README.md)

These terms name computing concepts used in this vault.
They are subject-field terms, not additions to the official STE dictionary.
Use the noun and verb forms only with the meanings specified here.
Add every new technical term in the same change that first uses it. Define its meaning and permitted form. Do not use a new term to hide unclear prose.

## Study and evidence terms

| Term | Meaning |
| --- | --- |
| study program | A named course of study that leads to a qualification |
| professional development | Study intended to extend professional knowledge or skills |
| graph color group | An Obsidian search group that assigns a color to matching notes |
| vault | The collection of Obsidian study notes |
| source reference | Data that identifies a source without a copy of its text |
| draft | A note with facts or course details that need a check |
| checked | A note supported by the stated source or calculation checks |
| example | A proposed case or procedure, without an execution claim |
| owner-reported observation | A result that the owner supplied |
| agent check | A check that the agent actually executed |
| recall question | A question to answer from memory before a source check |

## Computing nouns

| Term | Meaning |
| --- | --- |
| binary package | Prepared software and package-manager metadata |
| repository | A package source or an image store, as identified by context |
| dependency | A required program, library, or capability |
| metadata | Data that describes a resource or its contents |
| image | Immutable container content and runtime configuration |
| container | An instance of a container image |
| writable layer | Container-specific filesystem changes |
| volume | A Docker data store or an LVM storage object, as identified by context |
| registry | A service that stores and distributes container images |
| tag | A readable image reference that can change |
| digest | A content identifier calculated from a hash |
| loop device | A block device backed by a file |
| RAID array | A block device formed from multiple member devices |
| physical volume (PV) | A storage device prepared for LVM |
| volume group (VG) | A pool of LVM storage extents |
| logical volume (LV) | An LVM block device allocated from a VG |
| filesystem | The structure used to store and find files on storage |
| namespace | An isolated view of a class of Linux resources |
| listener | A socket that accepts incoming connections |
| loopback address | An address for the local network context |
| wildcard bind address | An address value that selects all local addresses in its address family |
| reverse proxy | A server that accepts requests and passes them to an upstream |
| upstream | An application or server to which a proxy sends requests |
| certificate | A signed document that binds an identity to a public key |
| unit | A systemd object that describes a service or another managed resource |
| journal | Structured log records stored by journald |
| log entry | One recorded event or request |
| metric | A measured value used to describe system or service state |
| WAF | A web application firewall that inspects HTTP transactions |
| anomaly score | A total from detection rules used for a policy decision |
| threshold | A value at which a configured decision applies |

## Computing verbs

| Verb | Technical action |
| --- | --- |
| authenticate | Check the identity claimed by a participant |
| bind | Assign a local address and port to a socket |
| execute | Carry out a computer command or instruction |
| verify | Check a digital signature or a specified computing constraint |
| run | Start or operate a program |
| compile | Convert source code into executable code |
| decrypt / encrypt | Convert between readable and protected data with a cryptographic key |
| format | Create a filesystem structure on a device |
| mount / unmount | Attach or detach a filesystem at a mount point |
| reload | Read and apply configuration without a full service stop |
| resolve | Obtain an address or another DNS record from a name |
| resize | Change the size of a storage object or filesystem |
| sign | Create a digital signature with a private key |
| synchronize | Make replicas consistent |
| validate | Check specified syntax, constraints, or identity rules |

Keep case-sensitive identifiers as written in commands and output.
Do not change names such as `proxy_pass`, `colorGroups`, or `Restart=on-failure` to match prose rules.
Official interface labels and code punctuation remain exact.
The Windows profile path contains Cyrillic characters. Keep that actual path unchanged.

## Python and mathematics terms

| Term | Meaning and permitted form |
| --- | --- |
| Python | Programming language used by the supplied lesson. Noun unless specified otherwise |
| CPython | Python implementation written mainly in C. Noun unless specified otherwise |
| Colab | Google service for hosted notebooks. Noun unless specified otherwise |
| Jupyter notebook | Document with executable code cells and text cells. Noun unless specified otherwise |
| IPython | Interactive Python environment with display and result caching. Noun unless specified otherwise |
| kernel | Process that executes notebook code and retains runtime state. Noun unless specified otherwise |
| code cell | Notebook section with executable code. Noun unless specified otherwise |
| text cell | Notebook section with formatted text. Noun unless specified otherwise |
| runtime | Environment and state used during program execution. Noun unless specified otherwise |
| object | Python data entity with a type, identity, and value. Noun unless specified otherwise |
| name binding | Association between a name and an object. Noun unless specified otherwise |
| assignment | Statement that associates a target with a value. Noun unless specified otherwise |
| reference | Association that permits access to an object. Noun unless specified otherwise |
| identity | Property that distinguishes one object from another. Noun unless specified otherwise |
| type | Classification that determines supported object operations. Noun unless specified otherwise |
| mutable | Adjective for an object that permits changes. Noun unless specified otherwise |
| immutable | Adjective for an object that prohibits changes to its own contents. Noun unless specified otherwise |
| garbage collection | Automatic management of unreachable objects. Noun unless specified otherwise |
| GIL | Global interpreter lock in standard CPython. Noun unless specified otherwise |
| free threading | Python execution without the global interpreter lock. Noun unless specified otherwise |
| integer | Number without a fractional part. Noun unless specified otherwise |
| floating-point number | Finite-precision numeric representation with an exponent. Noun unless specified otherwise |
| complex number | Number with real and imaginary parts. Noun unless specified otherwise |
| Boolean value | One of the logical values True and False. Noun unless specified otherwise |
| Unicode | Standard that assigns code points to characters. Noun unless specified otherwise |
| code point | Integer assigned to a character by a character standard. Noun unless specified otherwise |
| identifier | Name permitted by programming-language syntax. Noun unless specified otherwise |
| literal | Code notation that directly specifies a value. Noun unless specified otherwise |
| scientific notation | Numeric notation with a decimal exponent. Noun unless specified otherwise |
| binary | Adjective for base-two representation. Noun unless specified otherwise |
| octal | Adjective for base-eight representation. Noun unless specified otherwise |
| hexadecimal | Adjective for base-sixteen representation. Noun unless specified otherwise |
| string | Ordered sequence of text characters. Noun unless specified otherwise |
| raw string | String literal that preserves backslashes with specified syntax restrictions. Noun unless specified otherwise |
| f-string | String literal with embedded expressions. Noun unless specified otherwise |
| newline | Character that starts a new text line. Noun unless specified otherwise |
| backslash | Character used in escape sequences and specified syntax. Noun unless specified otherwise |
| list | Mutable ordered collection of item references. Noun unless specified otherwise |
| tuple | Ordered collection with fixed item references. Noun unless specified otherwise |
| dictionary | Mapping from unique hashable keys to values. Noun unless specified otherwise |
| mapping | Association between keys and values. Noun unless specified otherwise |
| hashable | Adjective for an object with a stable hash and compatible equality. Noun unless specified otherwise |
| set | Unordered collection of distinct hashable elements. Noun unless specified otherwise |
| built-in object | Object provided by the language environment. Noun unless specified otherwise |
| keyword | Word reserved by programming-language syntax. Noun unless specified otherwise |
| snake_case | Naming style with lowercase words separated by underscores. Noun unless specified otherwise |
| CapWords | Naming style with capitalized words for Python classes. Noun unless specified otherwise |
| camel case | Naming style that separates words with capital letters. Noun unless specified otherwise |
| function | Callable unit that performs an operation. Noun unless specified otherwise |
| class | Definition of an object type. Noun unless specified otherwise |
| expression | Code that produces a value. Noun unless specified otherwise |
| operand | Value on which an operator acts. Noun unless specified otherwise |
| operator | Syntax element that specifies an operation. Noun unless specified otherwise |
| floor division | Division that rounds the quotient downward. Noun unless specified otherwise |
| remainder | Value left after floor division and multiplication by the divisor. Noun unless specified otherwise |
| bitwise operation | Operation on the bits of integer values. Noun unless specified otherwise |
| exclusive OR | Operation whose output bit is one when the input bits differ. Noun unless specified otherwise |
| short-circuit evaluation | Evaluation that stops when an earlier operand determines the result. Noun unless specified otherwise |
| comparison chain | Sequence of comparisons with shared middle expressions. Noun unless specified otherwise |
| truth value | Logical interpretation of an object. Noun unless specified otherwise |
| conditional expression | Expression that selects one value from a condition. Noun unless specified otherwise |
| block | Group of statements with the same structural indentation. Noun unless specified otherwise |
| indentation | Leading whitespace that indicates code structure. Noun unless specified otherwise |
| control flow | Order in which a program executes instructions. Noun unless specified otherwise |
| parity | Classification of an integer as even or odd. Noun unless specified otherwise |
| disk | Set of points within a specified radius, including the boundary. Noun unless specified otherwise |
| radius | Distance from a center to a circle boundary. Noun unless specified otherwise |
| coordinate | Value that locates a point along an axis. Noun unless specified otherwise |
| squared distance | Sum of squared coordinate differences. Noun unless specified otherwise |
| rounding tolerance | Permitted difference for a numerical boundary check. Noun unless specified otherwise |

Python verb use: `bind` also means to associate a name with an object.
Python verb use: `display` means to present an object through an interactive output interface.

## Loop and function terms

| Term | Meaning and permitted form |
| --- | --- |
| loop | Repeated execution controlled by a condition or an iterable. Noun |
| iteration | One execution of a loop body. Noun |
| infinite loop | Loop that does not reach a terminating condition or exit. Noun |
| sentinel | Value that marks the end of an input sequence. Noun |
| accumulator | Variable that retains a running calculation result. Noun |
| counter | Variable that records successive counts. Noun |
| augmented assignment | Assignment that combines an operation with storage of its result. Noun |
| iterable | Object from which an iterator can be obtained. Noun |
| iterator | Object that supplies successive items and retains consumption state. Noun |
| range | Immutable sequence of integers specified by start, stop, and step. Noun |
| progression | Sequence whose values follow a specified rule. Noun |
| parameter | Named input in a function definition. Noun |
| argument | Value supplied in a function call. Noun |
| positional argument | Argument assigned according to its position. Noun |
| keyword argument | Argument supplied with a parameter name. Noun |
| keyword-only parameter | Parameter that must receive its argument by keyword. Noun |
| default value | Value used when a caller omits an optional argument. Noun |
| type annotation | Metadata that expresses an intended type. Noun |
| argument unpacking | Expansion of an iterable or mapping into call arguments. Noun |
| docstring | Initial string statement that documents a Python object. Noun |
| lambda | Expression that creates a function with one expression body. Noun |
| scope | Region in which a name binding is accessible. Noun |
| LEGB | Local, enclosing function, global, and built-in name lookup order. Noun |
| local name | Name bound within a function. Noun |
| global name | Name bound at module level. Noun |
| nested function | Function defined inside another function. Noun |
| recursion | Function execution that calls the same function again. Noun |
| module | Python unit with its own global namespace. Noun |
| percentage point | Unit for the arithmetic difference between percentages. Noun |
| timing command | Interactive command that measures execution duration. Noun |
| VIP | Customer classification that selects an additional example discount. Noun |

## Request-path clarification terms

| Term | Meaning and permitted form |
| --- | --- |
| traffic key | Secret key used to protect TLS records in one direction. Noun |
| SAN | Subject Alternative Name, the certificate extension used for service identity information. Noun |
| ECDHE | Ephemeral elliptic-curve Diffie-Hellman key agreement. Noun |
| handshake | Protocol exchange that establishes connection parameters and authentication. Noun |
| session resumption | Reuse of earlier TLS authentication state to establish a new connection. Noun |

## Certificate and service lifecycle terms

| Term | Meaning and permitted form |
| --- | --- |
| self-issued certificate | Certificate with matching subject and issuer names. Noun |
| self-signed certificate | Certificate whose signature verifies with its own public key. Noun |
| trust anchor | Explicitly trusted certificate or public-key information used to validate a chain. Noun |
| ACME | Protocol for automated certificate management and proof of identifier control. Noun |
| subreaper | Process that can adopt orphaned descendant processes. Noun |
| orphan process | Process whose immediate parent has terminated. Noun |
| PID namespace | Linux namespace with its own process identifier numbering and init process. Noun |
| start-rate limit | Restriction on repeated service start attempts. Noun |

## Observability terms

| Term | Meaning and permitted form |
| --- | --- |
| eBPF | Linux facility for programs attached to supported kernel hooks. Noun |
| bpftrace | Tracing tool and language based on eBPF. Noun |
| verifier | Kernel component that checks BPF program constraints before loading. Noun |
| hook | Supported attachment point for a program or observation. Noun |
| instrumentation | Mechanism that collects measurements or events from software. Noun |
| telemetry | Measurements and events collected from a system. Noun |
| OpenTelemetry | Open telemetry specifications, APIs, SDKs, and tools. Noun |
| OpenTelemetry Collector | Component that receives, processes, and exports telemetry. Noun |
| trace | Related spans that describe an execution path. Noun |
| span | Record of an operation within a trace. Noun |
| exporter | Component that sends telemetry to a destination. Noun |
| receiver | Component that accepts telemetry. Noun |
| semantic convention | Shared rule for telemetry names and attributes. Noun |
| syscall | System call from user space to the kernel. Noun |
| task name | Nonunique name associated with a Linux task. Noun |
| backend | System that receives data for storage, queries, or visualization. Noun |

## BPF lab terms

| Term | Meaning and permitted form |
| --- | --- |
| opensnoop | Tracing tool that reports supported file-open system calls. Noun |
| bpftool | Tool for BPF program, map, and related object inspection. Noun |
| BPF map | Kernel-managed data structure accessible through BPF interfaces. Noun |
| event buffer | Mechanism that transfers collected events to user space. Noun |
| user space | Execution context outside the kernel. Noun |
| kernel handler | Program invoked for a selected kernel event. Noun |
| ELF | Executable and Linkable Format for objects and executable content. Noun |
| BTF | BPF Type Format for type and related debugging metadata. Noun |
| JIT compilation | Translation into native instructions during loading or execution. Noun |
| tracefs | Linux filesystem interface for tracing. Noun |
| debugfs | Linux filesystem interface for debugging. Noun |
| capability | Separately controlled Linux privilege. Noun |
| program image | Executable code and associated process memory content. Noun |
| loader | Program that prepares and loads executable objects. Noun |

## GPU infrastructure terms

| Term | Meaning and permitted form |
| --- | --- |
| GPU | Processor with many execution units for parallel operations on data. Noun |
| inference | Use of a trained model to calculate output from input. Noun |
| model training | Calculation that adjusts model parameters from data. Noun |
| matrix multiplication | Calculation of a matrix product. Noun |
| GPU utilization | Percentage of a sample period in which one or more GPU kernels executed. Noun |
| nvidia-smi | NVIDIA command-line tool that shows GPU state and GPU processes. Noun |
| MIG | Multi-Instance GPU. NVIDIA division of one GPU into isolated GPU instances. Noun |
| GPU instance | Isolated part of a MIG GPU with dedicated compute and memory resources. Noun |
| streaming multiprocessor | NVIDIA GPU compute unit. Noun |
| Kubernetes | Container orchestration system for clusters of nodes. Noun |
| node | Machine that runs workloads in a Kubernetes cluster. Noun |
| scheduler | Component that selects a node for a workload. Noun |
| device plugin | Node component that advertises special hardware resources to Kubernetes. Noun |
| resource limit | Maximum quantity of a resource that a container can use. Noun |

## Java array terms

| Term | Meaning and permitted form |
| --- | --- |
| array | Java object with a fixed length that keeps elements of one type. Noun |
| array element | Value or reference at one index of an array. Noun |
| array index | Integer position of an element, from `0` to `length - 1`. Noun |
| array initializer | Comma-separated values in braces that create array content. Noun |
| primitive type | Java type such as `int` or `boolean` that is not a reference type. Noun |
| reference type | Java type whose variables keep references to objects. Noun |
| default element value | Value that Java assigns to a new array element. Noun |
| two-dimensional array | Array whose elements are references to arrays. Noun |
| jagged array | Two-dimensional array with rows of different lengths. Noun |
| flatten | Copy nested array elements to a one-dimensional array. Verb |
| for-each loop | Loop that reads each element of an array or collection in sequence. Noun |
| exception | Object that reports an error or a special condition during execution. Noun |
| checked exception | `Exception` subclass outside the `RuntimeException` hierarchy. Noun |
| unchecked exception | `RuntimeException` or one of its subclasses. Noun |
| shallow copy | New outer object that shares nested objects with the original. Noun |
| deep copy | Copy that has its own nested objects. Noun |
| binary search | Search that divides a sorted range into two parts at each step. Noun |
| constant time | Execution time that does not increase with input size, written O(1). Noun |

## Java string terms

| Term | Meaning and permitted form |
| --- | --- |
| concatenation | Operation that joins strings. Noun |
| `StringBuilder` | Java class for a changeable sequence of characters. Noun |
| string literal | String value written directly in source code. Noun |
| UTF-16 code unit | 16-bit unit of the UTF-16 encoding. Noun |
| regular expression | Pattern that matches text. Noun |
| locale | Set of language and region rules for text, numbers, and dates. Noun |
| format specifier | Template element, such as `%d`, that controls the text form of a value. Noun |
| palindrome | Text that reads the same in both directions. Noun |
| library | Code that other programmers wrote for use in many programs. Noun |
| standard library | Classes that come with the JDK. Noun |
| external library | Library that you add to a project, usually as a JAR file. Noun |
| Java module | Named group of Java packages, for example `java.base`. Noun |
| Java package | Named group of Java classes, for example `java.lang`. Noun |
| import | Declaration that makes a class from a different package available by its short name. Noun |
| JDK | Java Development Kit: the compiler, the runtime, and the standard library. Noun |
| decompiled code | Source code that a tool makes from compiled class files. Noun |
| substring | Continuous part of a string. Noun |
| Unix epoch | The moment 1970-01-01 00:00:00 UTC. Java counts time in milliseconds from it. Noun |
| timestamp | Number that identifies a moment, for example milliseconds after the Unix epoch. Noun |
| time zone | Region rule that changes a moment to a local date and time, for example `Europe/Moscow`. Noun |
| UTC | Coordinated Universal Time: the reference time with no time zone offset. Noun |
| deprecated | Marked in the API as a part that you must not use in new code. Adjective |
| format pattern | Text such as `yyyy-MM-dd` that sets the text form of a date. Noun |

## Java I/O terms

| Term | Meaning and permitted form |
| --- | --- |
| byte stream | Input or output that reads or writes bytes. Noun |
| character stream | Input or output that reads or writes characters. Noun |
| reader | Object that reads characters from a source. Noun |
| writer | Object that writes characters to a destination. Noun |
| buffer | Temporary storage for data before a read or write. Noun |
| flush | To send buffered data to its destination. Verb |
| charset | Mapping between characters and bytes. Noun |
| encoding | Conversion of characters to bytes. Noun |
| decoding | Conversion of bytes to characters. Noun |
| UTF-8 | Variable-length charset for Unicode text. Noun |
| UTF-16 | Charset that uses 16-bit code units. Noun |
| byte order mark (BOM) | Initial bytes that identify a charset and byte order. Noun |
| mojibake | Unreadable text caused by decoding with the wrong charset. Noun |
| try-with-resources | Java statement that closes resources at the end of a block. Noun |
| bridge class | `InputStreamReader` or `OutputStreamWriter`, which converts between byte and character streams. Noun |
| file stream | Java stream connected to a file, with a byte or a character interface. Noun |
| end of file (EOF) | Condition in which a stream has no more data to read. Noun |
| append mode | File mode that adds data after the existing content. Noun |
| ZIP archive | File that contains one or more compressed entries. Noun |
| ZIP entry | One file or directory in a ZIP archive. Noun |
| print stream | `PrintStream`, a byte output stream with `print` and `println` methods. Noun |
| print writer | `PrintWriter`, a character output stream with `print` and `println` methods. Noun |

## Java networking terms

| Term | Meaning and permitted form |
| --- | --- |
| socket | End point of a network connection, made of an address and a port. Noun |
| server socket | `ServerSocket`, a socket that listens on a port and accepts connections. Noun |
| port | Number that identifies a service on a host, from 0 to 65535. Noun |
| well-known port | Port from 1 to 1023 reserved for standard services. Noun |
| socket address | Combination of an address and a port that identifies a socket. Noun |
| TCP | Connection-oriented protocol that delivers bytes in order without message boundaries. Noun |
| HTTP | Application protocol for requests and responses in the web. Noun |
| HTTP request | Message with a method, a URI, and headers. Noun |
| HTTP response | Message with a status code, headers, and a body. Noun |
| status code | Three-digit number that reports the result of an HTTP request. Noun |
| HTTP client | `HttpClient`, the Java 11 API for HTTP requests. Noun |
| redirect | Server response that points the client to another URI. Noun |

## Java NIO terms

| Term | Meaning and permitted form |
| --- | --- |
| Java NIO | New I/O API from JDK 1.4, based on buffers and channels. Noun |
| channel | Connection to a data source that reads into a buffer and writes from a buffer. Noun |
| selector | Object that reports which registered channels are ready. Noun |
| selectable channel | Channel that can work in non-blocking mode, for example `SocketChannel`. Noun |
| heap buffer | Buffer backed by a Java array. Noun |
| direct buffer | Buffer outside the Java heap. Noun |
| flip | To set the limit to the position and the position to zero. Verb |
| clear | To set the position to zero and the limit to the capacity. Verb |
| non-blocking mode | Channel mode in which read and write return at once. Noun |
| zero-copy | Transfer that avoids a copy through user space. Noun. `transferTo` does not guarantee it |
| Path | Interface that represents a file or directory path. Noun |
| Files | Utility class for file and directory operations. Noun |

## Git and SSH terms

| Term | Meaning and permitted form |
| --- | --- |
| Git | Version control system that records the history of files. Noun |
| Git repository | Project folder with a `.git` database of commits. Noun |
| commit | Recorded state of the staged files in the history. Noun. Also the verb: to record such a state |
| working directory | Files of a repository on the disk that a user changes. Noun |
| staging area | List of changes for the next commit, also called the index. Noun |
| untracked file | File that Git has no record of. Noun |
| stage | To put a change in the staging area. Verb |
| remote repository | Copy of a repository on a server, for example GitHub. Noun |
| push | To send local commits to a remote repository. Verb |
| SSH key pair | Public key and private key that identify a user to an SSH server. Noun |
| public key | Part of a key pair that a user can give to other persons. Noun |
| private key | Secret part of a key pair. Noun |
| passphrase | Password that protects a private key. Noun |
| personal access token | Secret text that replaces a password for GitHub over HTTPS. Noun |
| branch | Name that points to one commit and moves with each new commit. Noun |
| `HEAD` | Reference to the current branch or commit. Noun |
| stash | To keep changes that are not committed in a separate store. Verb |
| merged branch | Branch whose commits are all in the current branch. Noun |
| merge commit | Commit with two parent commits that joins two branches. Noun |
| fast-forward | Merge that only moves a branch name forward, with no new commit. Noun |
| merge base | Last commit that two branches share. Noun |
| merge conflict | Merge result where both branches changed the same or neighboring lines. Noun |
| conflict marker | Line `<<<<<<<`, `=======`, or `>>>>>>>` that Git puts in a file with a merge conflict. Noun |

## Python collection terms

| Term | Meaning and permitted form |
| --- | --- |
| slice | Part of a sequence selected by start, stop, and step. Noun |
| list comprehension | Expression that makes a list from an iterable in one statement. Noun |
| `frozenset` | Immutable Python set. Noun |
| subset | Set whose items are all in a second set. Noun |
| symmetric difference | Items that are in exactly one of two sets. Noun |

## Python object-oriented terms

| Term | Meaning and permitted form |
| --- | --- |
| object-oriented programming (OOP) | Programming method that puts data and behavior together in objects. Noun |
| instance | One object made from a class. Noun |
| attribute | Name that an object has, for data or for a method. Noun |
| instance variable | Data that belongs to one instance. Noun |
| class variable | Data in a class that all its instances share. Noun |
| method | Function defined in a class. Noun |
| constructor | Method that sets the initial state of a new instance. In Python, `__init__`. Noun |
| getter | Method that gives the value of an attribute. Noun |
| setter | Method that changes the value of an attribute. Noun |
| encapsulation | Control of access to the data and methods of an object. Noun |
| name mangling | Python change of a `__attr` name to `_ClassName__attr`. Noun |
| polymorphism | Different behavior of different classes for the same method call. Noun |
| duck typing | Use of an object according to its methods, not its class. Noun |
| inheritance | Use of the attributes of one class by a second class. Noun |
| superclass | Class from which a second class inherits. Noun |
| subclass | Class that inherits from a second class. Noun |
| override | To replace a superclass method with a subclass method. Verb |
| abstract base class | Class that requires its subclasses to supply specified methods. Noun |

## NumPy and data analysis terms

| Term | Meaning and permitted form |
| --- | --- |
| NumPy | Python library for calculations on numeric arrays. Noun |
| NumPy array | Multidimensional `np.ndarray` object. Noun |
| vector | One-dimensional sequence of numbers. Noun |
| matrix | Two-dimensional table of numbers. Noun |
| tensor | Array with more than two axes. Noun |
| axis | One dimension of a NumPy array. Noun |
| aggregation | Calculation that gives one result from many values. Noun |
| view | NumPy array that shares its data with a second array. Noun |
| boolean mask | Array of `True` and `False` values that selects elements. Noun |
| identity matrix | Square matrix with ones on its diagonal and zeros at other positions. Noun |
| transpose | Matrix with rows and columns exchanged. Noun |
| pseudoinverse | Generalized inverse for a matrix that has no inverse. Noun |
| singular matrix | Square matrix that has no inverse. Noun |
| least squares | Method that finds the smallest sum of squared errors. Noun |
| normal equation | Formula that gives linear regression weights directly. Noun |
| seed | Initial value that makes random results reproducible. Noun |
| variance | Mean of the squared differences from the mean. Noun |
| standard deviation | Square root of the variance. Noun |
| moving average | Mean of a window that moves along a series. Noun |
| outlier | Value far from most other values. Noun |
| trend | Long-term direction of a series. Noun |
| seasonality | Pattern that repeats in a series at a fixed period. Noun |
| embedding | Vector of numbers that describes an item. Noun |
| feature | Input variable of a model. Noun |
| min-max normalization | Linear change of values to the range from 0 to 1. Noun |
| standardization | Change of values to mean 0 and standard deviation 1. Noun |
| RMSE | Root mean square error, a measure of prediction error. Noun |
| cosine similarity | Cosine of the angle between two vectors. Noun |
| sigmoid | Function that changes a number to a value from 0 to 1. Noun |
| softmax | Function that changes a vector to probabilities with sum 1. Noun |
| one-hot encoding | Vector of zeros with a one at the position of a class. Noun |

## pandas terms

| Term | Meaning and permitted form |
| --- | --- |
| pandas | Python library for tables of data. Noun |
| `Series` | One-dimensional pandas object with an index. Noun |
| `DataFrame` | Two-dimensional pandas table. Noun |
| dataset | Table of data for analysis. Noun |
| target | Column with the variable to predict. Noun |
| exploratory data analysis (EDA) | First examination of data with calculations and charts. Noun |
| missing value | Table position with no data, shown as `NaN`. Noun |
| label | Name of a row or column in a pandas index. Noun |
| filter | To select rows that agree with a condition. Verb |
| median | Middle value of sorted data. Noun |
| mode | Most frequent value. Noun |
| identifier column | Column with values that identify each row. Noun |

## Data project terms

| Term | Meaning and permitted form |
| --- | --- |
| merge | To join two tables by the values of key columns. Verb. Also the noun for this operation |
| left merge | Merge that keeps all rows of the first table. Noun |
| merge key | Column whose values connect the rows of two tables. Noun |
| hidden missing value | Text such as `Не указано` that marks data that does not exist. Noun |
| exchange rate | Price of one currency in a second currency. Noun |
| multi-label encoding | One `bool` column for each category, with more than one `True` value permitted in a row. Noun |
| histogram | Chart that shows the number of values in each range. Noun |
| box plot | Chart that shows the median, the middle 50% of values, and outliers. Noun |
| heatmap | Chart that shows values in a table as colors. Noun |
| scatter plot | Chart with one point for each pair of values. Noun |
| pivot table | Table of aggregated values for two categories. Noun |
| association | Relation between two variables, without a proved cause. Noun |

## Homework and EDA terms

| Term | Meaning and permitted form |
| --- | --- |
| autotest | Code cell that checks a solution with `assert` statements. Noun |
| conclusion | Text that states a fact from an output, its meaning, and its limit. Noun |
| binary feature | Feature with two values. Noun |
| categorical feature | Feature with named values and no order. Noun |
| ordinal feature | Feature with ordered values and steps that are not equal. Noun |
| redundant feature | Feature that another feature fully sets. Noun |
| correlation | Number from −1 to 1 that measures a linear relation between two columns. Noun |
| whisker | Line of a box plot that shows the range of values that are not outliers. Noun |

## Java exception terms

| Term | Meaning |
| --- | --- |
| Checked exception | An exception that the compiler requires the code to catch or declare if it can leave a method. |
| Exception cause | The original throwable that caused a second exception. |

## Java diagnostic terms

| Term | Meaning |
| --- | --- |
| Stack frame | An entry for one method call on a thread stack. |
| Thread dump | A record of thread states and stacks at a particular time. |

## Software development methods

| Term | Meaning and form |
| --- | --- |
| Waterfall | A model that arranges development phases in sequence. Noun |
| Agile | A set of values and principles for software development that emphasize feedback and adaptation. Proper name |
| requirement | A condition or function that a system must satisfy. Noun |
| feedback | Information that helps a team evaluate or change its work. Noun |
| specification | A description of the required behavior or design of a system. Noun |

## Software testing

| Term | Meaning and form |
| --- | --- |
| continuous integration (CI) | Frequent integration of changes with automatic builds and tests. Noun |
| test pyramid | A model with many small checks and fewer broad checks. Noun |
| unit test | A check of one isolated unit of behavior. Noun |
| integration test | A check of how components work together. Noun |
| end-to-end test (E2E test) | A check of a complete workflow through a system. Noun |
| smoke test | A quick check of critical functions before more tests. Noun |
| static analysis | Examination of code without execution. Noun |

## Algorithm analysis

| Term | Meaning and form |
| --- | --- |
| algorithm | A finite procedure to solve a problem. Noun |
| data structure | A way to organize data for access and modification. Noun |
| input size | A measure of the input, such as the number of array elements. Noun |
| time complexity | Growth of the work an algorithm does as input size increases. Noun |
| asymptotic bound | A limit on growth for all sufficiently large inputs. Noun |
| big O | An asymptotic upper bound. Noun |
| big Omega | An asymptotic lower bound. Noun |
| big Theta | A tight asymptotic bound. Noun |
| pass | One traversal of the active part of an array. Noun |
| swap | An exchange of values at two positions. Noun or verb |
| bubble sort | A sort that compares adjacent elements and exchanges them when necessary. Noun |
| selection sort | A sort that places an extreme remaining value in its final position on each pass. Noun |

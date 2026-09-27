Joey，如果我代入你而家個情況：

已經做緊 Support
有機會轉 Java Dev
可以睇到他們嘅 PR
對 root cause、debug、架構比 syntax 有興趣

咁我嘅目標唔會係：

成為 Java 大神

而係：

4-6 星期內，令面試官覺得你已經係半個 Developer。

面試官最想知道咩？

通常會測 4 樣：

1. Java 基礎

2. Spring Boot 基礎

3. System Understanding

4. Problem Solving


而你最容易贏人嘅地方係：

System Understanding
+
Problem Solving


唔係背 Java API。

Phase 1（今星期）

建立「系統地圖」

你話可以睇 PR。

非常好。

我會建立一個 Notion 或 Obsidian。

每個 PR 記：

PR 名稱

目的：
修復咩問題？
新增咩功能？

涉及模組：
User
Order
Payment
Notification

Java技術：
Controller
Service
JPA
Stream
Async

我唔明白：
???


例如

PR #123

新增 Email Notification

Flow:

User Create Order
    ↓
Order Service
    ↓
Send Email
    ↓
SMTP Service

Java Concepts:

@Service
@Autowired
Kafka
Exception Handling


慢慢會變成你嘅系統知識庫。

Phase 2

畫 Architecture Diagram

面試最加分。

每睇一個 Feature：

畫

Client
  ↓
API
  ↓
Controller
  ↓
Service
  ↓
Repository
  ↓
Database


跟住問：

如果出事呢？

例如：

Database Down

會點？

Network Timeout

會點？

Null Pointer

點處理？


Support 出身最大優勢係：

你會問：

Failure Mode

Dev 新手通常只識：

Happy Path

Java 學習優先次序

我會用 Interview ROI 排。

Tier 1

必識

OOP
Class
Object

Inheritance

Polymorphism

Encapsulation

Abstraction


呢個 100% 被問。

Collections
ArrayList

LinkedList

HashSet

HashMap


問法通常：

HashMap vs HashSet

ArrayList vs LinkedList

Exception
try
catch
finally


同埋：

Checked Exception

Unchecked Exception


呢個好多 Production 問題都關。

Tier 2

現代 Java

Lambda
x -> x.getName()

Stream
filter()
map()
collect()

Optional
Optional<User>


你睇 PR 應該經常見到。

Tier 3

Spring Boot

如果佢係 Java Backend。

基本上一定會問。

你要識：

@Controller

@RestController

@Service

@Repository


每個做咩。

以及：

Dependency Injection

@Autowired

Bean


面試題例子：

Why use Dependency Injection?

你要答到：

降低 coupling
方便 testing
由 Spring 管理 lifecycle

Tier 4

你最值得投資的部分

Concurrency

好多 Developer 都答得麻麻。

學：

Thread

ExecutorService

Future

CompletableFuture


然後理解：

Race Condition

Deadlock

Thread Pool


因為 Production 問題常見：

Request card住

Thread 用晒

CPU 100%

Lock住

Tier 5

JVM

呢個會令你由 Junior → Mid。

理解：

Heap

Stack

Garbage Collection


常見面試題：

NullPointerException

Memory Leak

OutOfMemoryError

StackOverflowError

我最推薦的準備方法

唔係背書。

係：

每日睇一個 PR

問自己：

1. 為什麼改？

2. Flow係點？

3. 用咗咩Java Concept？

4. 如果壞咗點Debug？


例如：

新增 Cache


你要諗：

為什麼加？

Latency高？

Database太慢？


之後：

Cache失效會點？

Data不一致會點？


呢種思考非常像 Senior Engineer。

面試前最後一星期

整理成一份「戰鬥地圖」

Company System

├─ Authentication
├─ Order
├─ Payment
├─ Notification
└─ Reporting


每個模組：

Purpose

Main Classes

Dependencies

Failure Scenario

如果我是你

我會用 70/20/10 法則

70%

讀他們 PR

了解系統

畫圖

20%

Java Core

OOP Collections Exception

10%

JVM Concurrency

因為面試官最後最有可能問：

「講下你最近睇過一個 PR，你理解到啲咩？」

如果你可以攞住白板畫出：

Request
 ↓
Controller
 ↓
Service
 ↓
Repository
 ↓
DB


然後講：

為什麼改
影響咩模組
Failure scenarios
如何 debug

你俾人嘅感覺已經唔係 Support 想轉 Dev。

而係：

一個已經開始用 Developer 思維睇系統嘅 Engineer。
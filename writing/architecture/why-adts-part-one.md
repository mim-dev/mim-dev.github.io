---
layout: article
title: Why ADTs? Part I — Implementation First
description: An exploration of the architectural value of Abstract Data Types through the implementation and review of a circular buffer supporting multiple producers.
permalink: /writing/architecture/why-adts-part-one/
---

# Why ADTs? Part I — Implementation First

In the [previous article](/writing/architecture/what-are-abstract-data-types/), we reasoned through what Abstract Data Types (ADTs) are and discussed the architectural lens I use when thinking about ADTs:

- **State** - the information that describes the ADT at any given point in time.
- **Operations** - the behaviors that observe or transform that state.
- **Constraints** - the rules that must remain true as operations are applied.

In this article, we explore the value of thinking in terms of ADTs — *designing* the type before *implementing* the type.  To maintain focus, I present this discussion in two parts, examining two approaches to the same engineering problem: implementation-first thinking and design-first thinking.

## The Need

Consider an embedded lead working on a system that needs a buffered serial output.

Commands arrive through a UART receive path—for example:

```
AT+RESET\r\n
```

The command must first be echoed back to the external sender over the UART transmit path. It is then processed, potentially producing a response such as:

```
RESET COMPLETE\r\n
```

The following illustrates the need:

<figure style="text-align: center;">
  <img
    src="/writing/architecture/images/producer_consumer.drawio.svg"
    alt="Multiple producers sharing a UART TX buffer"
    style="width: 700px; max-width: 100%; height: auto;">
  <figcaption style="font-style: italic;">
    Figure 1 — Multiple producers sharing a UART transmit buffer
  </figcaption>
</figure>

The lead describes the requirement to one of the engineers on the project:

> We need a multiple-producer, single-consumer buffer for UART transmit. Each producer may write multiple bytes, and each multi-byte write must remain atomic with respect to the other producers. Writes from different producers must not become interleaved.

The lead then goes to the white board to sketch out the interleave problem and what a correct output looks like:

<figure style="text-align: center;">
<img src="/writing/architecture/images/interleaving_problem.drawio.svg" alt="Interleaved and serialized output" style="width: 425px; max-width: 100%; height: auto;">
<figcaption style="font-style: italic;">Figure 2 — Interleaved vs serialized output</figcaption>
</figure>

At first glance, this sounds like a straightforward buffering problem. But it may also be where some important design decisions begin getting made implicitly.

### A Broader Concurrency Problem

Although I am framing this as a concrete embedded UART transmit problem, the same design problem appears anywhere multiple producers write into a shared stream or buffer. The producers might be tasks in an RTOS, threads in a server-side Java application, or concurrent execution contexts in a Swift application on iOS.

The implementation mechanisms differ, but the behavioral requirement is the same: one logical write must not be interleaved with another.

## The Solution

### Public Interface

Our intrepid engineer gets right to work. He recalls implementing a simple circular buffer in a previous project that could serve as the basis for this implementation. A circular buffer is a good candidate here: it is a well-known construct, relatively straightforward to implement and test, and, when sized appropriately, makes efficient use of memory without the need for continual memory allocation and deallocation.

Our engineer's previous buffer was somewhat simpler in that read and write operations were limited to a single element at a time. The implementation supported a single producer and a single consumer, so there was no concern about interleaving writes from multiple producers.

The implementation itself was straightforward, consisting of an internal array with head and tail indices. The read and write functions contained the logic necessary to advance these indices, wrap them around the boundaries of the array, handle underflow and overflow conditions, and manage the count.

> For the purposes of this discussion, we assume the original implementation correctly handles concurrent access by a single producer and a single consumer.

The starting code had five functions:

```c
#include <stddef.h>
#define RINGBUFFER_BUFFER_CAPACITY 1024

typedef struct {
    char buffer[RINGBUFFER_BUFFER_CAPACITY];
    size_t head;
    size_t tail;
    size_t count;
} RingBuffer;

typedef enum {
    RINGBUFFER_SUCCESS = 0,
    RINGBUFFER_GENERAL_ERROR,
    RINGBUFFER_BUFFER_FULL,
    RINGBUFFER_BUFFER_EMPTY,
    RINGBUFFER_INVALID_DATA,
} RingBufferResult;

RingBufferResult RingBufferInit(RingBuffer *buffer);
RingBufferResult RingBufferClear(RingBuffer *buffer);
size_t RingBufferCapacity(RingBuffer *buffer);

RingBufferResult RingBufferWrite(RingBuffer *buffer, char src);
RingBufferResult RingBufferRead(RingBuffer *buffer, char *result);
```

Our engineer determines the implementation now needs to support writing multiple elements.  However, as the single consumer is a UART transmit routine, there is no need to read multiple elements.  An additional write function accepting multiple elements is added:

```c
RingBufferResult RingBufferMultiWrite(RingBuffer *buffer, const char *src, size_t len);
```

Realizing that the buffer now needs to protect against interleaved writes from multiple producers, the error enumeration is also extended to notify the caller when a write is currently in progress :

```c
typedef enum {
    RINGBUFFER_SUCCESS = 0,
    RINGBUFFER_GENERAL_ERROR,
    RINGBUFFER_BUFFER_FULL,
    RINGBUFFER_BUFFER_EMPTY,
    RINGBUFFER_INVALID_DATA,
    RINGBUFFER_WRITE_BUSY
} RingBufferResult;
```

### Implementation

Our engineer, confident that his additions to the public interface fully satisfy the need articulated by his lead, now begins modifying his existing circular buffer implementation. 

He starts by extending the buffer's state structure to include a flag intended to prevent the interleaving of writes from multiple producers. Drawing on his knowledge of established patterns and practices, he recalls a mutex provides exclusive access to a shared resource.  Instead of simply calling it a 'busy' flag, he decides to name the new element to reflect its intended role:

```c
#include <stdbool.h>

typedef struct {
    char buffer[RINGBUFFER_BUFFER_CAPACITY];
    size_t head;
    size_t tail;
    size_t count;
    bool writeMutex;
} RingBuffer;
```

With what he considers a mutex now in place to protect access to buffer during a multi-element write, he turns his attention to the implementation of that function.

Reasoning that the index management logic has already been implemented and tested in the single-element read and write functions, the engineer decides to implement the multi-write function by iterating over the collection of supplied elements, calling the single element write function for each new element.  With some defensive checks up front and acquisition of the mutex, he leverages the existing implementation to add the new elements to the buffer.

```c
RingBufferResult RingBufferMultiWrite(RingBuffer *buffer, const char *src, size_t len)
{

    if (buffer == NULL || src == NULL
        || len == 0 || len > RINGBUFFER_BUFFER_CAPACITY) {
        return RINGBUFFER_INVALID_DATA;
    }

    if (buffer->writeMutex == true) {
        return RINGBUFFER_WRITE_BUSY;
    }

    buffer->writeMutex = true;
    RingBufferResult result = RINGBUFFER_SUCCESS;
    for (size_t newElementIndex = 0; newElementIndex < len; newElementIndex++) {
        result = RingBufferWrite(buffer, src[newElementIndex]);
        if (result != RINGBUFFER_SUCCESS) {
            break;
        }
    }

    buffer->writeMutex = false;
    return result;
}
```

In walking through his implementation with another engineer, they realize that the acquisition of the mutex must be atomic. The following code therefore needs to be protected within a critical section:
```c
if (buffer->writeMutex == true) {
        return RINGBUFFER_WRITE_BUSY;
    }

buffer->writeMutex = true;
```

Knowing that his target application is a bare-metal application executing on a Cortex-M0 processor, he can leverage the `PRIMASK` register and CMSIS core functions to implement a critical section by temporarily disabling interrupts :

```c
uint32_t interruptState = __get_PRIMASK();
__disable_irq();

if (buffer->writeMutex == true) {
    __set_PRIMASK(interruptState);
    return RINGBUFFER_WRITE_BUSY;
}

buffer->writeMutex = true;

__set_PRIMASK(interruptState);
```

With these changes in place and some initial testing completed, our developer is ready for a formal code review.

## The Review

Our engineer implemented a number of engineering decisions that, when considered individually, were reasonable: 

- Leveraged an existing, tested code base.
- Promoted code reuse by having the multi-write  function call the single-element write function, which contained the index management logic.
- Exercised disciplined naming by ensuring the name communicated the purpose of the functions and variables.
- Drew upon established software patterns and practices, identifying a mutex as a potential solution to prevent interleaved writes.
- Used an established ARM CMSIS approach for implementing a critical section on the target platform.

### Architectural Concerns

However, taking a step back from the individual elements of the implementation and examining the solution as a whole, a number of architectural concerns come to light.

#### Isolation of the Write Operations

While the implementation protects the buffer resource through a mutex, it only does so within the multi-write function.  Other producers can still invoke the single-element write function while a multi-element write is in progress, failing to realize the original interleaving constraint.  

The implementation must either ensure all public write functions acquire the resource before invoking a common internal write function or restrict the visibility of the existing single-element write function to the RingBuffer translation unit by declaring it `static`. 

#### Partial Writes

Our engineer performed a check in the multi-write function to ensure buffer capacity was adequate. However he checked the *overall* capacity of the buffer instead of the *available* capacity.

Without defined operational constraints to handle multi-element writes that cannot complete, the solution assumes the write simply stops at the point of failure.  Is this the desired behavior?  Should the operation continue by overwriting older data, or roll back the partial write?  If partial writes are permitted, how does the caller determine how many elements were successfully written?

While our engineer is not entirely at fault as the original requirements were incomplete, an implementation first approach can result in behavioral decisions being made implicitly rather than deliberately, particularly when addressing edge cases.

#### Single Responsibility Principle

Single Responsibility Principle (SRP) should be applied at multiple levels - system -> component -> function.  Our example deserves a look at the buffer (component level) as well as the multi-write operation (function level).

At the component level, the mutex is embedded in the buffer implementation.  While an internal mutex is not necessarily a code smell, in our implementation it is applied selectively, undermining the guarantee against interleaved writes. Additionally, the mechanism for acquiring exclusive access to the resource is now tightly coupled to the component's core responsibility of buffering data.

At the function level, the multi-write operation forces the caller to implement bifurcated error logic: handling write issues such as insufficient capacity and invalid inputs, and handling resource contention. These two error paths are orthogonal. Write issues relate to the buffer's ability to fulfill the write request, while contention relates to the caller's ability to acquire exclusive access to the buffer. The concern is not the number or complexity of the potential error conditions, but that they originate from two distinct responsibilities and may require fundamentally different recovery strategies.

#### Platform Affinity

As a consequence of not clearly defining responsibility boundaries, a previously platform-independent circular buffer implementation is now tied to the ARM Cortex-M family of processors.

Separating the mechanism for acquiring exclusive access to a resource from the resource itself allows the circular buffer to remain platform agnostic. The same buffer design is equally applicable to a Kotlin implementation on an Android device or a C implementation on an STMicroelectronics STM32F070RB microcontroller.

## Summary

We have followed the hypothetical progression of the development of a circular buffer that needed to support a multiple producer system while preventing write interleaving.  While hypothetical, I have seen this exact scenario play out many times.  The implementation first approach often produces immediate results much quicker but potentially at the expense of later refactoring to address implicitly defined behaviors, extensibility concerns, and defects.

Thinking about our components in terms of ADTs allows us to change the narrative from *"How do I make this work?"* to *"What behavior are we promising?"*. This upfront design effort does not necessarily extend our delivery times. While some projects warrant comprehensive UML models and formal design documentation, others can benefit from a few hours of collaborative design at a whiteboard, with hand-drawn diagrams and bullet points defining the ADTs. Regardless of the scale of the project or the formality of the design process, thinking in terms of ADTs provides a foundation for establishing clear architectural boundaries and strengthening behavioral contracts through the explicit consideration of state and constraints.

Many of the architectural concerns in our circular buffer implementation trace back to the implemention of what our engineer thought was a mutex.  To explore how thinking in terms of ADTs - *design first thinking* - can lead to an improved design, let's start with a simple question:

**What is a mutex**?
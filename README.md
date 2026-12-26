# Understanding XDP Offload, SmartNIC Architecture, and Why Native XDP Is Faster Than Generic XDP

To understand why XDP offload is possible and why Native XDP performs significantly better than Generic XDP, we first need to understand what actually happens when a network packet arrives at a server.

The important thing to understand is that XDP is not simply a faster way of writing firewall rules. It changes where packet processing happens inside the networking stack. Depending on the execution mode, an eBPF program can run inside the Linux kernel immediately after a network card receives a packet, or it can run directly on a programmable processor inside the network card itself.

These are two different approaches to packet processing, and understanding the difference requires looking at the network card architecture, CPU instruction sets, DMA, kernel memory management, eBPF verification, JIT compilation, and the Linux networking stack.

Let's start with the hardware.

## 1. Understanding the Hardware Behind XDP Offload

### 1.1 Traditional Network Interface Cards

A Network Interface Card, commonly called a NIC, is the hardware responsible for connecting a computer to a network.

When a packet arrives from the network, the NIC must receive the incoming electrical or optical signals, reconstruct the packet, and transfer its data into the computer's memory.

Traditional NICs are primarily designed to perform a specific set of networking operations. They contain dedicated hardware circuits for tasks such as:

- Ethernet frame reception and transmission.
- Frame validation.
- Checksum calculation.
- DMA transfers.
- Packet queue management.
- Interrupt generation.

These operations are implemented using fixed-function hardware.

**What does fixed-function hardware mean?**

A fixed-function hardware component is designed to perform a particular operation. Its behaviour is determined by its physical circuit design rather than by a general-purpose program that the operating system can freely modify.

For example, a traditional NIC has hardware logic that understands Ethernet frames. It can receive a frame, identify its destination information, and transfer the frame into system memory.

However, it cannot normally execute an arbitrary program written by an administrator to inspect packet headers, evaluate custom conditions, and decide whether to drop or redirect a packet.

That decision is traditionally handled by the server's CPU.

### 1.2 What Happens When a Packet Arrives?

Imagine that a server receives an Ethernet packet.

The NIC receives the packet and uses DMA to transfer the packet data into a memory buffer allocated in the server's RAM.

**DMA stands for Direct Memory Access.**

Normally, when a processor needs to move data, it must execute instructions to perform the transfer. DMA allows a hardware device to transfer data directly into or out of memory without requiring the CPU to copy every individual byte.

The NIC uses DMA because copying every incoming packet through CPU instructions would introduce unnecessary processing overhead.

The process generally looks like this:

1. The NIC receives an Ethernet frame.
2. It identifies an available receive buffer associated with an RX queue.
3. It transfers the packet data into that buffer using DMA.
4. It updates the receive queue information to indicate that a packet has arrived.
5. The host networking driver processes the received packet.
6. Linux continues processing the packet through its networking stack.

**What is an RX queue?**

An RX queue, or receive queue, is a data structure used by the NIC and its driver to manage incoming packets.

Think of it as a shared arrangement between the network card and the operating system.

The NIC places information about received packets into the receive queue, while the driver consumes that information and processes the corresponding packet buffers.

Modern NICs normally support multiple RX queues so that incoming traffic can be distributed across multiple CPU cores.

This is important because packet processing can become a bottleneck when millions of packets arrive every second.

However, there is a limitation with traditional networking hardware: the NIC normally transfers the packet into host memory before the Linux networking stack decides what to do with it.

This means that even if the server eventually decides to discard the packet, the packet has already consumed host memory bandwidth and some host-side processing resources.

This is where programmable network hardware becomes interesting.

## 2. What Exactly Is a SmartNIC?

A SmartNIC is a network interface card that contains additional processing capabilities beyond traditional packet reception and transmission.

Instead of depending entirely on the server's CPU to process network traffic, a SmartNIC can execute certain networking operations directly on the card.

This is possible because some SmartNICs contain their own programmable processors.

Think about what happens when you install a graphics card in a computer.

A graphics card does not simply transfer graphical data to the CPU and ask the CPU to calculate every pixel. It has its own GPU, memory, and processing units that perform graphical computations independently.

A SmartNIC follows a similar idea, except its hardware is designed for networking operations.

It can receive packets, inspect their headers, perform calculations, maintain networking state, and make forwarding or filtering decisions without requiring the host CPU to execute every packet processing instruction.

### 2.1 What Is a RISC Core?

One important component found in programmable network processors is a RISC core.

RISC stands for Reduced Instruction Set Computer.

To understand this, we need to understand what an instruction set is.

A processor does not directly understand programming languages such as C, Python, or Java.

A C program must eventually be translated into machine instructions that the processor understands.

An instruction set is essentially the collection of operations that a particular processor knows how to execute.

For example, a processor might understand instructions for:

- Moving data between registers.
- Adding and subtracting numbers.
- Performing logical operations.
- Comparing values.
- Jumping to another instruction.
- Reading and writing memory.

Different processor architectures support different instruction sets.

For example:

- x86-64 is commonly used by Intel and AMD server processors.
- ARM64 is commonly used in mobile devices, servers, and embedded systems.
- NFP processors use an instruction set designed for Netronome's network processing hardware.

RISC processors generally use a relatively simple and regular instruction set, making it possible to implement efficient processing cores with predictable execution characteristics.

However, RISC does not mean that a processor is automatically slow or less capable. It describes an approach to processor instruction set design.

### 2.2 Why Does a SmartNIC Need RISC Cores?

Consider a SmartNIC that receives thousands or millions of packets.

Each packet might need to undergo several operations:

1. Read the Ethernet header.
2. Identify the source and destination MAC addresses.
3. Examine the IP header.
4. Check the source IP address.
5. Check the destination IP address.
6. Inspect the protocol field.
7. Decide whether the packet should be dropped or forwarded.

A fixed-function ASIC can perform predefined operations like these.

However, what happens when an administrator wants to implement a custom filtering policy?

For example:

```c
if (source_ip == 192.168.1.100)
    return XDP_DROP;

return XDP_PASS;
```

The administrator wants the network hardware to execute a custom decision that was not necessarily built into its fixed-function circuitry.

This is where programmable processing cores become useful.

The SmartNIC's processor can execute instructions representing the filtering logic.

Instead of asking the host CPU to inspect every packet, the network processor performs the necessary operations directly on the card.

### 2.3 Netronome Network Flow Processor (NFP)

A good example of this architecture is the Netronome Agilio family of SmartNICs.

These cards use a Network Flow Processor, commonly referred to as an NFP.

The NFP is a programmable network processing architecture containing multiple processing cores and dedicated hardware resources.

One important concept here is parallel packet processing.

A conventional CPU might execute packet processing instructions on a limited number of general-purpose cores. An NFP uses multiple specialized processing cores to handle networking workloads concurrently.

These cores can execute packet processing instructions independently, allowing the hardware to process multiple packets or packet flows simultaneously.

**What is a packet flow?**

A packet flow is a group of packets that belong to the same communication session or connection.

For example, packets travelling between:

```text
192.168.1.10:50000
        |
        |
        v
203.0.113.20:443
```

can be identified as belonging to a particular network flow using information such as source IP, destination IP, source port, destination port, and protocol.

The NFP architecture is designed to process these networking workloads efficiently.

Importantly, not every SmartNIC uses the same processor architecture. Netronome NFP hardware is a specific example. NVIDIA BlueField, for instance, uses a different combination of programmable networking hardware and Arm processing cores.

The important concept is that a SmartNIC has processing resources capable of executing networking logic independently of the server's main CPU.

## 3. What Does XDP Offload Actually Mean?

Now that we understand programmable network hardware, we can introduce XDP offloading.

XDP stands for eXpress Data Path.

It is a Linux kernel technology that allows developers to execute eBPF programs at an early stage of packet reception.

Normally, an XDP program executes on the server's CPU.

However, supported SmartNICs can execute compatible XDP programs directly on the network card.

This execution mode is called Hardware Offload or XDP Offload.

Linux identifies this mode as:

```text
xdpoffload
```

The idea is straightforward:

Instead of sending every incoming packet to the server's CPU for inspection, the NIC executes the packet filtering logic itself.

Consider a simple firewall rule:

```c
SEC("xdp")
int firewall(struct xdp_md *ctx)
{
    return XDP_DROP;
}
```

This program instructs XDP to discard every packet it processes.

In normal Native XDP mode, the server's CPU executes this program.

In Offloaded XDP mode, the SmartNIC executes the corresponding program using its own processing hardware.

The difference is where the instructions execute.

| Execution mode | Where does the program execute? |
|---|---|
| Generic XDP | Host CPU, after an skb has been created |
| Native XDP | Host CPU, inside the network driver |
| Offloaded XDP | Programmable processor inside the NIC |

This distinction is extremely important because hardware offloading is not simply moving the existing Linux kernel program to another CPU core.

The program must be translated into instructions that the network card's processor understands.

That brings us to JIT compilation.

## 4. Understanding eBPF JIT Compilation for SmartNICs

### 4.1 What Is eBPF Bytecode?

When developers write an XDP program in C, the program is not directly executed as ordinary C code.

Instead, the compiler translates the C source code into eBPF instructions.

eBPF is a virtual instruction set designed to execute programs inside the Linux kernel under strict safety restrictions.

For example, consider:

```c
if (ip->protocol == IPPROTO_TCP)
    return XDP_DROP;

return XDP_PASS;
```

The compiler translates this logic into a sequence of eBPF instructions representing operations such as:

- Loading packet data.
- Reading a particular memory location.
- Comparing values.
- Performing conditional jumps.
- Returning an XDP action.

These instructions form the eBPF bytecode.

The important thing to understand is that eBPF bytecode is not the native machine code of your server's processor or the SmartNIC's processor.

It is an intermediate instruction representation.

This allows the same general eBPF program to be translated for different processor architectures, provided the target environment supports the required operations.

### 4.2 What Is JIT Compilation?

JIT stands for Just-In-Time compilation.

It is the process of translating an intermediate representation, such as eBPF bytecode, into native machine instructions that a particular processor can execute directly.

Let's consider a normal Linux server.

Suppose the server has an AMD processor using the x86-64 instruction set.

The Linux kernel can use its x86-64 eBPF JIT compiler to translate eBPF instructions into x86-64 machine code.

The CPU then executes those native instructions.

Now consider a Netronome SmartNIC.

Its NFP processor does not understand x86-64 machine instructions.

It has its own instruction set.

Therefore, translating eBPF bytecode into x86-64 instructions would be useless because those instructions cannot be executed by the NFP processor.

Instead, the eBPF program must be translated into the instruction set supported by the NFP.

This is where the NFP-specific JIT compiler comes into the picture.

### 4.3 Where Is the NIC JIT Compiler Located?

This is an important distinction.

People sometimes assume that the SmartNIC receives eBPF bytecode and then compiles it internally.

That is not necessarily how the Netronome NFP implementation works.

The NFP-specific JIT compiler is implemented in the Linux kernel's Netronome driver.

For example, the Linux kernel source contains the following components:

```text
drivers/
  net/
    ethernet/
      netronome/
        nfp/
          bpf/
            verifier.c
            jit.c
```

The `verifier.c` file contains NFP-specific verification and compatibility checks.

The `jit.c` file contains the NFP-specific code generation logic.

This means that the host system participates in preparing the program for the SmartNIC.

The driver translates the eBPF instructions into instructions supported by the NFP processor.

The resulting machine code is then transferred to the NIC through the driver's hardware programming mechanisms.

The SmartNIC executes the translated instructions.

In other words:

**The compiler can run on the host, while the compiled program runs on the NIC.**

This is exactly the same general concept as cross-compilation.

Cross-compilation means generating machine code for a different processor architecture from the one on which the compiler itself is running.

For example, an x86-64 Linux server can generate machine code for an ARM processor without itself being an ARM processor.

Likewise, the Netronome driver can generate NFP instructions on the host and install them on the SmartNIC.

This distinction is important because the JIT compiler and the processor executing the generated code do not have to reside on the same hardware.

## 5. How Does the eBPF Verifier Participate in Hardware Offloading?

Now we have reached one of the most important parts of the entire process.

Before the SmartNIC can execute an eBPF program, Linux must make sure that the program is safe and compatible with the target hardware.

This is the responsibility of the eBPF verifier.

### 5.1 What Is the eBPF Verifier?

The eBPF verifier is a component inside the Linux kernel that analyses eBPF programs before they are allowed to execute.

Remember that eBPF programs can execute inside the kernel, which is a highly privileged part of the operating system.

If an ordinary user application crashes, it generally affects that application.

However, if an incorrectly written program corrupts kernel memory, it can potentially crash the entire operating system.

The verifier exists to prevent this type of problem.

It performs several important checks.

**Memory access validation**

An eBPF program should not be allowed to access arbitrary memory locations.

For example, consider a program that reads an IP header from a packet.

The verifier needs to establish that the program checks whether the required packet data is available before accessing it.

Otherwise, the program might attempt to read beyond the actual packet boundary.

**Control flow validation**

The verifier analyses the possible execution paths through the program.

It ensures that the program cannot execute indefinitely.

This is important because an infinite loop inside a kernel packet processing path could prevent the system from processing other packets.

**Register validation**

eBPF uses virtual registers to store values during execution.

The verifier tracks the values stored in these registers and determines whether they are valid before they are used.

For example, if a register contains a pointer to packet data, the verifier tracks the boundaries within which that pointer can safely be used.

**Helper function validation**

eBPF programs cannot call arbitrary kernel functions.

They can only use supported helper functions and other permitted interfaces.

The verifier checks whether the program uses operations permitted for its program type and execution environment.

### 5.2 Does the Verifier Directly Call the NIC's JIT Compiler?

Not exactly.

This is an important detail that is often misunderstood.

The standard eBPF verifier is not simply a component that calls a JIT compiler whenever it sees an offloaded program.

Hardware offloading introduces additional work because the target processor has different capabilities from the host CPU.

For example, a SmartNIC might not support every eBPF instruction, helper function, or map type.

Therefore, the offloading process needs to establish two things:

1. The program satisfies the normal eBPF safety requirements.
2. The program can be represented using operations supported by the target hardware.

Linux provides an offload infrastructure that allows a network driver to participate in this process.

The NFP driver implements hardware specific verification and compilation functionality.

The driver can reject unsupported instructions, unsupported helper calls, and operations that cannot be represented by its hardware.

This means that a program can pass the general eBPF verifier but still fail to load in hardware offload mode.

For example, imagine a program that uses a helper function that is supported by the Linux kernel but is not implemented by the SmartNIC.

The program might work perfectly in Native XDP mode.

However, the same program might be rejected in Offloaded XDP mode because the NIC cannot execute the required operation.

This is why hardware compatibility is an additional requirement.

### 5.3 What Happens When We Load an Offloaded XDP Program?

Let's follow the process from the beginning.

Suppose we have written a simple XDP firewall in C.

```c
SEC("xdp")
int firewall(struct xdp_md *ctx)
{
    return XDP_DROP;
}
```

We compile it using Clang.

The compiler produces an ELF object file containing eBPF instructions and related metadata.

**What is an ELF object file?**

ELF stands for Executable and Linkable Format.

It is a standard binary file format used by Linux to represent executable programs, object files, and shared libraries.

In this case, the object file contains the compiled eBPF program that the loading application will submit to the kernel.

Now consider the following sequence.

**Step 1: The loader requests hardware offloading**

A userspace application loads the program and requests that it be attached to a particular network interface in hardware offload mode.

For example:

```bash
ip link set dev eth0 xdp offload obj firewall.o sec xdp
```

The important part is `offload`.

It tells Linux that the program must be installed in the network hardware rather than simply executed by the host CPU.

**Step 2: Linux performs the general verification**

The kernel receives the program and sends it through the normal eBPF verification process.

The verifier examines the program's instructions, memory accesses, control flow, register usage, and permitted operations.

If the program violates the safety requirements, loading is rejected.

**Step 3: The offload infrastructure involves the NIC driver**

Once the program has passed the necessary verification stages, Linux uses its networking offload infrastructure to communicate with the network device driver.

The driver implements the necessary network device operations to support hardware offloading.

In Linux networking, these operations are exposed through the `ndo_bpf` interface.

**What is ndo_bpf?**

`ndo_bpf` is a network device operation implemented by a network driver.

It allows the kernel to communicate BPF-related operations to the driver.

For example, when Linux needs to install an XDP program in hardware, the driver receives the corresponding request through this interface.

The driver then performs the hardware-specific work.

This is where the Netronome driver becomes important.

**Step 4: The NFP-specific verification and translation take place**

The NFP driver checks whether the program can be supported by its hardware.

It examines the instructions and handles the translation of supported eBPF operations into the NFP instruction set.

This is where the NFP-specific JIT compiler comes into play.

**Step 5: The NFP JIT generates native instructions**

The JIT compiler translates the eBPF program into instructions that the NFP processor understands.

For example, a conditional statement in the original C program becomes a sequence of native operations involving register comparisons and conditional branches.

The resulting instructions are no longer ordinary eBPF bytecode.

They are instructions intended for the NFP architecture.

**Step 6: The generated program is installed on the NIC**

The driver uses the hardware programming mechanisms provided by the NFP platform to transfer and install the generated program.

The precise implementation involves hardware-specific firmware interfaces, instruction memory, and device management mechanisms.

The important point is that the generated machine code is installed in the SmartNIC's processing environment.

It is not simply copied into the host CPU's normal executable memory.

**Step 7: The SmartNIC executes the program**

Once the program is successfully installed, the NIC can execute the filtering logic as packets arrive.

For our example:

```c
return XDP_DROP;
```

the NFP processor executes the corresponding native instructions and returns a drop decision.

The host CPU no longer needs to execute the XDP program for every packet handled by that offloaded path.

The overall process can be represented as:

```text
        XDP Program Written in C
                  |
                  v
             Clang / LLVM
                  |
                  v
             eBPF Bytecode
                  |
                  v
          Linux eBPF Verifier
                  |
                  v
          Hardware Offload Path
                  |
                  v
             NFP Driver
                  |
                  v
        NFP-Specific Verification
                  |
                  v
            NFP JIT Compiler
                  |
                  v
          NFP Native Instructions
                  |
                  v
          Transfer to SmartNIC
                  |
                  v
          NFP Processing Cores
                  |
                  v
          Execute XDP Logic
```

The key distinction is that the host kernel is responsible for safely preparing and installing the program, while the SmartNIC is responsible for executing it.

The kernel does not need to invoke its host CPU JIT and then send x86 machine code to the NIC. It uses the target-specific translation path to generate instructions for the NFP.

## 6. What Actually Happens When the Offloaded Program Receives a Packet?

Let's return to our firewall example.

Assume that we have successfully installed the XDP_DROP program on the SmartNIC.

Now an external computer sends a packet to the server.

In an ordinary networking configuration, the NIC receives the packet and transfers it into host memory through DMA.

However, in a hardware offload configuration, the SmartNIC can execute the offloaded packet processing logic using its own processing hardware.

A simplified packet processing flow looks like this:

```text
       Incoming Ethernet Packet
                  |
                  v
          SmartNIC Receives
             the Packet
                  |
                  v
          NFP Processing Core
                  |
                  v
          Execute XDP Program
                  |
                  v
          Evaluate XDP Action
                  |
             XDP_DROP
                  |
                  v
           Discard Packet
```

The important difference is that the packet can be discarded inside the network card without being delivered to the host's normal networking receive path.

This avoids sending the packet through the host CPU's packet processing path.

It also avoids the normal host-side packet buffer processing that would otherwise be required.

**Does this mean the host CPU uses absolutely zero resources?**

Not necessarily.

The host still has responsibilities such as configuring the device, managing the driver, setting up queues, loading programs, and handling control-plane operations.

There can also be hardware and driver specific resource management overhead.

However, the host CPU does not need to execute the offloaded XDP filtering instructions for each packet handled entirely by the NIC.

This is particularly useful in high traffic environments where a server receives enormous amounts of unwanted traffic.

For example, imagine a server receiving 10 million packets per second, of which 8 million should be discarded.

Without early filtering, the host networking infrastructure must process a significant amount of unnecessary traffic.

With hardware offloading, the SmartNIC can discard compatible unwanted traffic before it enters the host's normal packet processing path.

This reduces host CPU involvement and can also reduce pressure on the PCIe connection and host memory subsystem.

---

# 7. Understanding Native XDP and Generic XDP

Now let's move to the second part of the topic.

Hardware offloading explains how XDP can execute on a network card.

However, even when we are not using a SmartNIC, XDP can still provide significant performance improvements over traditional packet processing.

This is where Native XDP comes in.

To understand why Native XDP is faster than Generic XDP, we need to understand one particular Linux kernel data structure:

`sk_buff`.

### 7.1 What Is an sk_buff?

`sk_buff` is short for socket buffer.

It is one of the most important data structures in the Linux networking stack.

When Linux receives a network packet, it needs more than just the actual bytes of that packet.

The networking stack needs additional information to manage and process it.

For example:

- Where the packet data is stored.
- How large the packet is.
- Which network device received it.
- Which protocol the packet belongs to.
- Where the network and transport headers are located.
- Whether the packet contains fragments.
- Whether checksum processing has already occurred.
- Other metadata required by the networking stack.

The `sk_buff` structure provides a way to manage packet data together with this additional information.

Think of it as a management structure associated with a packet.

Imagine receiving a parcel.

The parcel itself contains the actual items.

However, the delivery system also needs information such as:

- Sender address.
- Destination address.
- Package size.
- Delivery status.
- Tracking information.

The package and its tracking information are different things.

Similarly, an `sk_buff` contains metadata describing and managing the packet, while the actual packet bytes are stored in an associated data buffer.

An important distinction is that `sk_buff` is not simply a wrapper containing a complete duplicate of the packet.

It is a kernel structure that references and manages packet data, with additional metadata and associated memory management information.

### 7.2 Why Does Linux Need sk_buff?

Linux has a complex networking stack.

Once a packet enters the networking stack, it might need to undergo:

1. Protocol identification.
2. Network layer processing.
3. Routing decisions.
4. Netfilter firewall processing.
5. Transport layer processing.
6. Socket delivery.

Different networking components need access to packet information.

The `sk_buff` structure provides a common representation that allows these components to work with packet data.

For example, when an IPv4 packet arrives, Linux needs to determine its destination address and decide whether the packet should be delivered locally or forwarded to another network.

The networking stack uses the packet information and associated metadata to perform these operations.

The `sk_buff` structure makes this packet management possible.

However, creating and managing these structures introduces processing overhead.

This becomes particularly important when a server handles millions of small packets.

### 7.3 What Is Generic XDP?

Generic XDP is an execution mode that allows XDP programs to run without requiring native XDP support in the network interface driver.

This is useful because not every network driver implements the necessary XDP functionality.

Generic XDP provides compatibility by integrating the XDP execution point into the existing Linux networking receive path.

However, there is a performance trade-off.

By the time a packet reaches the Generic XDP execution point, Linux has already performed some of the normal packet reception work.

Most importantly, an `sk_buff` has already been allocated.

The simplified process looks like this:

```text
        Incoming Packet
              |
              v
          NIC Receives
              |
              v
        DMA to Host RAM
              |
              v
       Linux Network Driver
              |
              v
        Allocate sk_buff
              |
              v
       Prepare Packet Metadata
              |
              v
        Generic XDP Hook
              |
              v
       Execute eBPF Program
              |
              v
         XDP_DROP
              |
              v
        Discard Packet
```

Notice something important.

The kernel has already allocated and prepared the socket buffer before executing the XDP program.

Now imagine that the program immediately returns:

```c
return XDP_DROP;
```

Linux has already spent resources preparing the packet.

The packet is then discarded.

This means that some processing overhead was incurred even though the packet was ultimately rejected.

That is one of the major disadvantages of Generic XDP.

## 8. What Is Native XDP and Why Is It Faster?

Native XDP is also called Driver Mode XDP.

Unlike Generic XDP, Native XDP is integrated directly into the network driver's receive processing path.

The important difference is that the XDP program executes before the kernel allocates an `sk_buff` for the packet.

This allows XDP to make a decision much earlier.

### 8.1 Where Exactly Does Native XDP Execute?

Let's look at what happens when the NIC receives a packet.

The NIC uses DMA to place incoming packet data into a memory buffer prepared by the driver.

The driver manages these buffers and the receive descriptors associated with them.

**What is a descriptor?**

A descriptor is a small data structure that contains information about a buffer or an operation.

In a receive queue, a descriptor generally identifies a memory buffer that the NIC can use to place an incoming packet.

The driver prepares receive buffers and provides their addresses to the NIC.

When the NIC receives a packet, it transfers the packet data into one of these buffers and updates the corresponding receive descriptor to indicate that the packet has arrived.

The driver then processes the completed receive descriptor.

This is where Native XDP becomes interesting.

Instead of immediately creating an `sk_buff`, the driver provides the packet buffer to the XDP processing mechanism.

The XDP program executes directly on the host CPU using the packet data already present in memory.

The simplified execution path looks like this:

```text
        Incoming Packet
              |
              v
          NIC Receives
              |
              v
        DMA to Host RAM
              |
              v
       Driver Processes RX
          Descriptor
              |
              v
       Prepare XDP Buffer
              |
              v
         Native XDP Hook
              |
              v
       Execute eBPF Program
              |
              v
          XDP_DROP
              |
              v
        Recycle Buffer
```

Notice what is missing.

There is no need to allocate an `sk_buff` before executing the XDP program.

The packet can be inspected and discarded using the existing receive buffer.

This saves work.

### 8.2 What Is an xdp_buff?

Native XDP uses a data structure called `xdp_buff`.

It represents the packet buffer presented to the XDP program.

It provides information such as:

- The beginning of the packet data.
- The end of the packet data.
- The metadata area associated with the packet.
- The underlying receive buffer information.

The XDP program accesses the packet through the XDP context, which exposes the packet's data boundaries.

For example:

```c
SEC("xdp")
int firewall(struct xdp_md *ctx)
{
    void *data = (void *)(long)ctx->data;
    void *data_end = (void *)(long)ctx->data_end;

    if (data + 14 > data_end)
        return XDP_DROP;

    return XDP_PASS;
}
```

Here:

`ctx->data` points to the beginning of the accessible packet data.

`ctx->data_end` points to the end of the accessible packet data.

The program checks whether the packet contains enough bytes before attempting to access the Ethernet header.

This is important because accessing memory outside the packet boundary would be unsafe.

The verifier checks these memory access operations before the program is allowed to execute.

The important point is that `xdp_buff` is a lightweight representation of the packet buffer used during XDP processing.

It is not equivalent to creating a full `sk_buff` for every packet.

### 8.3 What Happens When Native XDP Returns XDP_DROP?

Let's assume that an incoming packet is unwanted.

The XDP program executes:

```c
return XDP_DROP;
```

The driver receives this action and handles the packet accordingly.

The packet does not need to continue through the normal Linux networking stack.

The driver can recycle or reuse the underlying receive buffer according to its buffer management implementation.

This is important.

The kernel does not need to allocate an `sk_buff`, populate all its associated metadata, and then discard the packet.

The packet can be rejected much earlier.

### 8.4 Why Does This Improve Performance?

There are several reasons.

**1. Avoiding sk_buff allocation**

Generic XDP requires an `sk_buff` before the XDP program executes.

Native XDP does not.

Avoiding this allocation and initialization reduces per-packet processing work.

**2. Fewer memory operations**

Creating and preparing an `sk_buff` involves managing kernel data structures and packet metadata.

Native XDP avoids this work for packets that are dropped immediately.

**3. Earlier packet filtering**

Native XDP executes directly in the driver's receive path.

Unwanted packets can be discarded before they enter the rest of the networking stack.

**4. Reduced CPU instructions**

The CPU executes fewer instructions to process a packet that is immediately dropped.

This matters because packet processing is repeated for every incoming packet.

Even a small reduction in instructions per packet can become significant at high packet rates.

**5. Reduced memory management overhead**

The kernel does not need to perform the normal socket buffer allocation and initialization for packets that Native XDP drops.

The existing receive buffer can instead be recycled.

This reduces unnecessary memory management work.

---

## 9. Understanding RX Rings and Why They Are Different from BPF Ring Buffers

There is one more concept worth understanding because the terminology can become confusing.

When discussing Native XDP and Generic XDP, people sometimes refer to ring buffers and packet processing.

However, we need to distinguish between two completely different mechanisms:

1. NIC RX descriptor rings.
2. eBPF ring buffer maps.

They serve different purposes.

### 9.1 What Is an RX Descriptor Ring?

An RX descriptor ring is a circular data structure used by the network card and its driver to manage incoming packets.

It contains descriptors that refer to receive buffers.

Think about a circular queue with 1024 entries.

Each entry represents a descriptor that the NIC can use to identify a buffer for an incoming packet.

The driver prepares the descriptors and makes them available to the NIC.

The NIC receives packets and fills the corresponding buffers.

It then updates the descriptors to indicate that the buffers contain received packets.

The driver processes the completed descriptors and makes buffers available again.

The word ring is used because the queue is managed circularly.

When the NIC or driver reaches the end of the descriptor array, it wraps around to the beginning.

A simplified representation:

```text
           RX DESCRIPTOR RING

        +----------------------+
        | Descriptor 0         |
        | Descriptor 1         |
        | Descriptor 2         |
        | Descriptor 3         |
        | Descriptor 4         |
        | Descriptor 5         |
        | ...                  |
        | Descriptor 1023      |
        +----------------------+

        NIC produces packets
                |
                v
        Driver consumes packets
                |
                v
        Buffers recycled
```

The NIC and driver coordinate their work using these descriptors and associated queue state.

**Does Native XDP use a different RX ring from Generic XDP?**

Not inherently.

Both execution modes can use the NIC's receive queues and descriptor rings.

The difference is where the XDP program executes relative to packet buffer processing.

In Native XDP, the driver invokes the XDP program before constructing an `sk_buff`.

In Generic XDP, the packet has already been converted into an `sk_buff` before the generic XDP hook executes.

Therefore, the performance difference is not because Native XDP has a magical faster ring buffer.

It is because Native XDP executes earlier and avoids the socket buffer allocation and preparation required by Generic XDP.

### 9.2 What Is an eBPF Ring Buffer?

An eBPF ring buffer is a different mechanism.

It is a map type used to transfer events or data from eBPF programs to userspace applications.

For example, imagine that you are writing an XDP firewall.

You want the firewall to discard unwanted packets, but you also want to record information about them.

Instead of sending the entire packet through the networking stack, you might record information such as:

```text
Source IP: 192.168.1.100
Destination IP: 10.0.0.5
Protocol: TCP
Action: DROP
```

The eBPF program can submit this information to an eBPF ring buffer.

A userspace monitoring application can then consume these events.

The process looks like this:

```text
          Incoming Packet
                 |
                 v
             XDP Program
                 |
                 v
          Identify Packet
                 |
                 v
          Record Event
                 |
                 v
          BPF Ring Buffer
                 |
                 v
          Userspace Monitor
```

The ring buffer allows the kernel and userspace application to exchange event information efficiently.

It is not responsible for receiving Ethernet packets from the NIC.

It is also not the mechanism responsible for the performance difference between Native XDP and Generic XDP.

There is another important detail here.

Not every XDP program needs an eBPF ring buffer.

A simple firewall that only drops packets does not need to send events to userspace.

It can simply return `XDP_DROP`.

Also, hardware offloaded XDP has restrictions on which map types and helpers it can use. A normal host eBPF ring buffer should not be assumed to be available to an offloaded NFP program.

---

## 10. Comparing Generic XDP, Native XDP, and Hardware Offloaded XDP

Now that we understand the individual components, we can compare the three execution modes.

| Feature | Generic XDP | Native XDP | Offloaded XDP |
|---|---|---|---|
| Execution location | Host CPU | Host CPU | SmartNIC processor |
| Requires driver XDP support | No | Yes | Yes, with hardware support |
| Uses host CPU for XDP execution | Yes | Yes | No, for offloaded execution |
| Executes before skb allocation | No | Yes | Hardware dependent |
| Requires programmable NIC | No | No | Yes |
| Uses eBPF verifier | Yes | Yes | Yes, with offload compatibility checks |
| Requires target-specific JIT | Host execution path | Host execution path | Hardware-specific translation |
| Can reduce host packet processing | Yes, compared with later stack processing | Yes | Yes, including host XDP execution |

The biggest difference is the execution location.

Generic XDP executes after the packet has entered the normal host networking receive path far enough for an `sk_buff` to be created.

Native XDP executes earlier, directly inside the network driver's receive path.

Offloaded XDP moves the execution away from the host CPU and onto supported networking hardware.

These approaches provide different levels of flexibility and hardware requirements.

Generic XDP provides compatibility.

Native XDP provides early packet processing without requiring a SmartNIC.

Offloaded XDP provides the ability to execute supported packet processing logic directly on the network hardware.

## 11. Putting Everything Together: A Practical Example

Let's imagine that we are building a DDoS protection system for a Linux server.

The server receives millions of packets every second, and many of them originate from unwanted sources.

Our objective is to discard unwanted packets as early as possible.

We implement an XDP firewall that checks the source IP address of incoming packets.

For example:

```c
SEC("xdp")
int firewall(struct xdp_md *ctx)
{
    // Inspect packet headers

    // Check source IP against filtering rules

    // Drop unwanted traffic
    return XDP_DROP;
}
```

Now let's see what happens in each execution mode.

### Scenario A: Generic XDP

1. The NIC receives the packet.
2. The packet is transferred into host memory using DMA.
3. The Linux driver processes the received packet.
4. Linux allocates an `sk_buff`.
5. The Generic XDP hook executes.
6. The eBPF program examines the packet.
7. The program returns `XDP_DROP`.
8. Linux discards the packet.

The problem is that Linux has already performed some packet management work before deciding to drop the packet.

### Scenario B: Native XDP

1. The NIC receives the packet.
2. The packet is transferred into host memory using DMA.
3. The driver processes the receive descriptor.
4. The driver provides the packet buffer to the XDP processing mechanism.
5. The eBPF program executes directly on the host CPU.
6. The program examines the source IP address.
7. The program returns `XDP_DROP`.
8. The driver handles the drop and recycles the buffer.

Notice that the `sk_buff` allocation never happened.

The packet was discarded before entering the normal networking stack.

### Scenario C: Hardware Offloaded XDP

1. The SmartNIC receives the packet.
2. The programmable network processor receives access to the packet data.
3. An NFP processing core executes the previously installed XDP program.
4. The program examines the source IP address.
5. The program returns `XDP_DROP`.
6. The SmartNIC discards the packet internally.

The host CPU does not need to execute the XDP program or process that dropped packet through its normal receive path.

This is the fundamental advantage of hardware offloading.

The filtering logic executes where the packet is received.

---

## 12. Why Does This Matter in High Performance Networking?

The real benefit becomes clear when we consider packet rates.

Imagine processing 10 million packets per second.

Even if processing an individual packet requires only a relatively small amount of CPU time, the total cost becomes substantial when multiplied by millions of packets.

For example, consider a simplified hypothetical situation:

- Generic XDP requires 1,000 CPU instructions of processing work per packet.
- Native XDP requires 500 CPU instructions per packet.

At 10 million packets per second:

Generic XDP:

```text
10,000,000 × 1,000

= 10 billion instructions per second
```

Native XDP:

```text
10,000,000 × 500

= 5 billion instructions per second
```

These numbers are purely illustrative, not actual benchmark results.

The point is that reducing the amount of work required for every packet can produce significant savings at high packet rates.

Hardware offloading takes this concept further by moving the supported filtering operations to the network card.

This is particularly useful for:

- DDoS protection.
- High performance firewalls.
- Network traffic filtering.
- Load balancing.
- Packet classification.
- Network security appliances.
- High throughput networking infrastructure.

However, hardware offloading is not automatically the best solution for every workload.

SmartNICs have their own instruction set, memory limitations, supported operations, and programming restrictions.

Not every eBPF program can be offloaded.

Native XDP remains extremely useful because it provides high performance packet processing while retaining access to the broader Linux kernel environment.

---

## 13. The Most Important Concepts to Remember

Let's connect everything we have discussed.

**RISC core:** A programmable processor core that executes instructions using a reduced instruction set architecture. Network processors such as Netronome NFP use specialized processing cores to handle networking operations.

**NFP:** Netronome's Network Flow Processor. It is a programmable network processing architecture that allows networking operations to execute directly on the SmartNIC.

**eBPF bytecode:** The intermediate instructions produced when a compiler translates an eBPF program written in C or another supported language.

**eBPF verifier:** The Linux kernel component that checks whether an eBPF program satisfies safety requirements before execution. Hardware offloading also requires target-specific compatibility checks.

**JIT compiler:** A compiler that translates eBPF instructions into native machine instructions for a particular processor architecture.

**NFP JIT:** The NFP-specific compiler implemented in the Netronome Linux driver. It generates instructions for the NFP processor rather than the host CPU.

**ndo_bpf:** The network device driver operation through which Linux communicates BPF-related requests to a network driver.

**DMA:** Direct Memory Access. A mechanism that allows the NIC to transfer packet data directly into host memory without the CPU copying every byte.

**RX descriptor ring:** A circular queue of descriptors used by the NIC and driver to manage incoming packet buffers.

**sk_buff:** A Linux kernel structure used to manage packet data and associated networking metadata.

**xdp_buff:** A lightweight packet buffer representation used by XDP when processing packets in the driver receive path.

**Generic XDP:** An execution mode that runs XDP after the packet has already been converted into an `sk_buff`.

**Native XDP:** An execution mode that runs the XDP program directly inside the network driver's receive path, before `sk_buff` allocation.

**Offloaded XDP:** An execution mode that runs a supported XDP program directly on programmable network hardware instead of the host CPU.

**BPF ring buffer:** A mechanism for transferring events and data from eBPF programs to userspace. It is separate from the NIC's RX descriptor ring.

---

## 14. Final Understanding

There are really two different performance improvements happening here.

The first improvement comes from changing where the program executes.

Hardware offloading allows a SmartNIC to execute supported eBPF instructions using its own programmable processing cores. The host kernel verifies the program, the hardware-specific driver checks compatibility, and the NFP JIT translates the program into instructions that the SmartNIC understands. The driver then installs the generated instructions on the device.

The second improvement comes from changing when the program executes.

Native XDP runs before the Linux networking stack allocates an `sk_buff`. It can inspect the packet using the existing receive buffer and discard unwanted traffic immediately. Generic XDP executes later, after the socket buffer has already been created and initialized.

**The central idea is this:**

Hardware offloading reduces the involvement of the host CPU by moving packet processing onto the network card. Native XDP reduces the amount of work performed by the host CPU by executing packet filtering earlier in the networking receive path.

Both approaches aim to eliminate unnecessary packet processing, but they achieve that goal at different levels of the networking architecture.

---

### Further technical reading

These are useful references if you want to understand the actual Linux implementation rather than just the concepts:

1. [Linux kernel BPF architecture and design](https://docs.kernel.org/bpf/) — Official kernel documentation covering eBPF, verification, execution and JIT compilation.

2. [Cilium BPF Architecture](https://docs.cilium.io/en/stable/reference-guides/bpf/architecture/) — Explains BPF architecture, JIT compilation, XDP and hardware offloading.

3. [Netronome eBPF/XDP SIGCOMM presentation](https://conferences.sigcomm.org/sigcomm/2018/files/slides/hda/paper_1.2.pdf) — Particularly useful for understanding the NFP architecture, its JIT compiler and how eBPF programs are translated for SmartNIC execution.

4. [Linux NFP verifier implementation](https://github.com/torvalds/linux/blob/master/drivers/net/ethernet/netronome/nfp/bpf/verifier.c) — Actual driver source code showing NFP-specific verification.

5. [Linux NFP JIT implementation](https://github.com/torvalds/linux/blob/master/drivers/net/ethernet/netronome/nfp/bpf/jit.c) — Actual implementation of the NFP-specific eBPF compiler.

6. [XDP program documentation](https://docs.ebpf.io/linux/program-type/BPF_PROG_TYPE_XDP/) — Explains XDP execution modes, attachment flags, supported operations and program context.

**One particularly important thing to remember when studying this topic:** Native XDP and Offloaded XDP are not the same thing. Native XDP still executes eBPF instructions on the server's CPU. Offloaded XDP executes translated instructions on the SmartNIC's processor. That distinction is fundamental to understanding the entire architecture.

## Virtual Machines ##

A cloud virtual machine emulates a physical computer, running its own operating system and apps with
virtualized resources. It’s isolated from the host system, 
allowing users to perform secure tasks like testing apps or using different operating systems while 
optimizing physical hardware.

** Hypervisors **

A hypervisor is a software application that you can use to run multiple virtual machines (VMs) on a single physical machine.
In modern computing infrastructure, hypervisors act as an intermediary between the hardware and multiple operating system (OS) instances.
The hypervisor allocates the underlying physical computing resources, such as CPU and memory, to individual virtual machines as required. 
A hypervisor allows every virtual machine to have its own operating system and applications.

** VM Migration, Live Migration **

VM migration moves a virtual machine from one physical host to another. Standard migration requires the VM to be powered off, causing downtime. 
Live migration transfers the VM's memory state while it continues running, making the move invisible to users and applications. 
Cloud providers use live migration for hardware maintenance, load balancing across physical hosts, and fault tolerance when hardware shows signs of failure.


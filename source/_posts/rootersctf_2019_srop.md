---
tags:
  - srop
categories: CTF题解
title: rootersctf_2019_srop
---
这道题没有开启PIE，ida打开如下：可以看到程序很简单，主要是利用read的漏洞
![](images/a1.png)
![](images/a2.png)
由于这道题的gadget几乎没有，只有图中的pop rax这几个，那么我们就要设法写入binsh到某地址，在ida中可以看到.data段很合适：
![](images/a3.png)
在gdb中也可以看到0x402000到0x403000都是可写的，那么保险起见，我们就把栈迁移到0x402500。
本来一开始，我的想法是：==栈迁移写入binsh+srop==
- 第一次read将rbp覆盖成0x402500+0x80,然后返回地址就改成系统调用read前的准备阶段`mov edi,0`的地址，来写入/bin/sh到0x402500,末尾的leave;ret就完成栈迁移，但是这样的做法并没有成功，gdb调试时，我看到第二次read的地址是在栈上，后来仔细去研究了汇编才注意到这里的read是`lea rsi, [rsp+40h+buf]`,也就是以rsp来定位的，虽然能换算成rbp的定位方式，但是汇编层面来看，只认rsp的定位——这也就意味着，要想栈迁移到.data写入binsh，就得提前把rsp迁过去——这显然自相矛盾了，无法做到。另外值得一提的是，这里buf的位置实际上是rsp-40h(gdb里可以看到，ida伪代码里显示的是错误的)，也就是在红区，这是因为这个漏洞函数里只调用了系统调用，只有syscall，没有普通函数调用时的call，编译器就认为它是叶子函数，为了优化性能就直接使用红区储存数据。做题时遇到这种**以rsp定位或者开头没有sub的**，就要格外留意是不是使用了**红区**。
于是就得换一个方法：先用srop调用read写入数据，再调用一次srop执行`execve("/bin/sh\x00",0,0)`——即==srop+栈迁移+srop==
- 首先，用srop调用`read(0,data_addr,1024)`。值得注意的是，在这个frame中，我们需要把rip填为syscall，而执行完syscall，程序读取了我们的第二段payload之后，rip继续执行`leave;ret`，这就是一次顺理成章的栈迁移，所以我们要在第一段frame中把rbp填成`data_addr`,这样rsp在leave中迁移过去后，ret就会去执行data_addr中的rop链，最终拿到shell。
相关的脚本如图：
![](images/a4.png)
最后打通：远程的忘截图了，就用本地的代表吧
![](images/a5.png)





校验和（英语：Checksum）是[冗余校验](https://zh.wikipedia.org/wiki/%E5%86%97%E4%BD%99%E6%A0%A1%E9%AA%8C)的一种形式。 它是通过[错误检测](https://zh.wikipedia.org/w/index.php?title=%E9%94%99%E8%AF%AF%E6%A3%80%E6%B5%8B&action=edit&redlink=1)方法，对经过空间（如[通信](https://zh.wikipedia.org/wiki/%E9%80%9A%E4%BF%A1)）或时间（如[计算机存储](https://zh.wikipedia.org/wiki/%E9%9B%BB%E8%85%A6%E8%A8%98%E6%86%B6%E9%AB%94)）所传送数据的完整性进行检查的一种简单方法。
计算机领域常见的校验和的方法有[循环冗余校验](https://zh.wikipedia.org/wiki/%E5%BE%AA%E7%8E%AF%E5%86%97%E4%BD%99%E6%A0%A1%E9%AA%8C)（CRC）、[MD5](https://zh.wikipedia.org/wiki/MD5)、[SHA家族](https://zh.wikipedia.org/wiki/SHA%E5%AE%B6%E6%97%8F)。

# 常用校验算法介绍
**CRC**

CRC全称为Cyclic Redundancy Check，又叫循环冗余校验。CRC是目前使用中最老的一种校验算法，它是由W. Wesley Peterson在1961年发表的论文中提出，CRC是种根据网络数据封包或电脑档案等数据产生简短固定位数校验码的一种散列函數（HASH，把任意长度的输入通过散列算法，最终变换成固定长度的摘要输出，其结果就是散列值，按照HASH算法，HASH具有单向性，不可逆性），主要用来检测或校验数据传输或者保存后可能出现的错误。生成的数字在传输或者储存之前计算出来并且附加到数据后面，然后接收方进行检验确定数据是否发生变化。**CRC算法虽然放碰撞能力差，但性能优于MD5和SHA算法，因此常用于对数据一致性校验要求不高但性能要求高的场景，比如本地设备数据IO读写，涉及各软、硬件模块间的数据传递，通常用于检测软件BUG（如踩内存）、硬件故障（如Bit反转、磁盘故障）引起的数据损坏问题。**

**MD5**

MD5全称为Message-Digest Algorithm 5，又叫摘要算法和哈希算法。是Ronald L. Rivest在1992年间提出的，MD5由MD4、MD3、MD2改进而来，MD5散列长度通常是128位，是目前被大量广泛使用的散列算法之一，主要用于密码加密和文件校验等，虽然MD5比CRC的安全可靠性要高的多，但目前已经找到可行的破解方法。

**SHA**

SHA全称为Secure Hash Algorithm，又叫安全散列算法。SHA是由美国国家安全局（NSA）所设计，并由美国国家标准与技术研究院（NIST）发布，SHA家族算法有SHA-1、SHA-224、SHA-256、SHA-384和SHA-512（后四者通常并称SHA2），原理和MD4、MD5相似。SHA可将一个最大2^64位（2305843009213693952字节）信息，转换成一串160位（20字节）的散列值（摘要信息），是目前应用最广的HASH算法。同MD5一样，从理论角度，SHA1也不是绝对可靠，目前也已经找到SHA1的碰撞条件，但“实用”的碰撞算法软件还没出现。于是美国NIST又开始使用SHA2，研究更新的加密算法。

# CRC算法原理及实现

**CRC原理**

CRC 校验的基本思想是利用线性编码理论，在发送端根据要传送的k位二进制码序列，以一定的规则产生一个校验用的监督码（既 CRC 码）r位，并附在信息后边，构成
一个新的二进制码序列数共(k+r)位，最后发送出去。在接收端，则根据信息码和CRC码之间所遵循的规则进行检验，以确定传送中是否出错。
16位的CRC码产生的规则是先将要发送的二进制序列数左移 16 位（既乘以2^16 ）后，再除以一个多项式，最后所得到的余数既是 CRC 码，如式（2-1）式所示，其中B(X)表
示n位的二进制序列数，G(X)为多项式，Q(X)为整数，R(X)是余数（既 CRC 码）。

![image](https://github.com/SmallRunPig/WiKi/assets/138548373/8f1c80d1-c7db-41cd-9e9a-13033d33d20d)

求CRC码所采用[模2加减运算法则](https://cloud.tencent.com/developer/article/2147587)，既是不带进位和借位的按位加减，这种加减运算实际上就是逻辑上的异或运算，加法和减法等价，乘法和除法运算与普通代数式的乘除法运算是一样，符合同样的规律。生成CRC码的多项式如下，其中CRC-16和CRC-CCITT产生16位的CRC码，而CRC-32则产生的是32位的CRC码。本文不讨论32位的CRC算法，有兴趣的朋友可以根据本文的思路自己去推导计算方法。

![image](https://github.com/SmallRunPig/WiKi/assets/138548373/c17f6cf8-5839-421c-b315-2aa9889517b6)

接收方将接收到的二进制序列数（包括信息码和CRC码）除以多项式，如果余数为0，则说明传输中无错误发生，否则说明传输有误，关于其原理这里不再多述。用软件计算CRC码时，接收方可以将接收到的信息码求CRC码，比较结果和接收到的CRC码是否相同。

**按位计算CRC**
对于一个二进制序列数可以表示为式(3-1):

![image](https://github.com/SmallRunPig/WiKi/assets/138548373/a262a338-1658-4e46-81d3-301bd5465480)

求此二进制序列数的CRC码时，先乘以2^16后（既左移16位），再除以多项式G(X)，所得的余数既是所要求的CRC码。如式(3-2)所示：

![image](https://github.com/SmallRunPig/WiKi/assets/138548373/16f1a301-c829-4a63-b6e1-27d2ab3f4733)

其中Qn(X)为整数，Rn(X)为16位二进制余数。将式(3-3)代入式(3-2)得：

![image](https://github.com/SmallRunPig/WiKi/assets/138548373/43aa0e8d-a2ac-406a-9418-17e2c8e49010)

其中Qn-1(X)为整数，Rn-1(X)为16位二进制余数，将式(3-5)代入式(3-4)，如上类推，最后得到：

![image](https://github.com/SmallRunPig/WiKi/assets/138548373/78483730-46a3-4d25-9bd1-94b59d5490e6)

根据 CRC 的定义，很显然，十六位二进制数R0(X)既是我们要求的CRC码。
式(3-5)是编程计算CRC的关键，它说明计算本位后的 CRC 码等于上一位CR 码乘以2后除以多项式，所得的余数再加上本位值除以多项式所得的余数。由此不难理解下面求CRC码的C语言程序。*ptr指向发送缓冲区的首字节，len是要发送的总字节数，0x1021与多项式有关。

`unsigned int cal_crc(unsigned char *ptr, unsigned char len) {`

 `unsigned char i;`

 `unsigned int crc=0;`

 `while(len--!=0) {`

 `for(i=0x80; i!=0; i/=2) {`

 `if((crc&0x8000)!=0) {crc*=2; crc^=0x1021;} /* 余式 CRC 乘以 2 再求 CRC */`

 `else crc*=2;`

`if((*ptr&i)!=0) crc^=0x1021; /* 再加上本位的 CRC */`

 `}`

 `ptr++;`

 `}`

 `return(crc);`

`}`

按位计算CRC虽然代码简单，所占用的内存比较少，但其最大的缺点就是一位一位地计算会占用很多的处理器处理时间，尤其在高速通讯的场合，这个缺点更是不可容忍。

**按字节计算 CRC**
对于一个二进制序列数可以按字节表示为式(4-1)，其中Bn(X )为一个字节(共8位)。

![image](https://github.com/SmallRunPig/WiKi/assets/138548373/bf500dc7-beb4-45e6-a5db-ab004ab7e455)

![image](https://github.com/SmallRunPig/WiKi/assets/138548373/5af1a35d-119d-482d-b8d0-fe640f57e795)

其中RnH(X)是 Rn(X)的高八位，RnL8(X)是Rn(X)的低八位。将式（4-5）代入式（4-4），经整理后得：

![image](https://github.com/SmallRunPig/WiKi/assets/138548373/4015ae6a-7c0e-4981-b46d-87243490a53a)

很显然，十六位二进制数R0(X)既是我们要求的CRC码。
式(4-7)是编写按字节计算CRC程序的关键，它说明计算本字节后的CRC码等于上一字节余式CRC码的低8位左移8位后，再加上上一字节CRC右移8位（也既取高8位）和本字节之和后所求得的 CRC码，如果我们把8位二进制序列数的CRC全部计算出来，放如一个表里，采用查表法，可以大大提高计算速度。由此不难理解下面按字节CRC码的C语言程序。*ptr指向发送缓冲区的首字节，len是要发送的总字节数，CRC余式表是按0x11021多项式求出的。

`unsigned int cal_crc(unsigned char *ptr, unsigned char len) {`

 `unsigned int crc;`

 `unsigned char da;`

 `unsigned int crc_ta[256]={ /* CRC 余式表 */`

 `0x0000, 0x1021, 0x2042, 0x3063, 0x4084, 0x50a5, 0x60c6, 0x70e7,`
`0x8108, 0x9129, 0xa14a, 0xb16b, 0xc18c, 0xd1ad, 0xe1ce, 0xf1ef,`
 `0x 1231, 0x0210, 0x3273, 0x2252, 0x52b5, 0x4294, 0x72f7, 0x62d6,`
 `0x9339, 0x8318, 0xb37b, 0xa35a, 0xd3bd, 0xc39c, 0xf3ff, 0xe3de,`
 `0x2462, 0x3443, 0x0420, 0x1401, 0x64e6, 0x74c7, 0x44a4, 0x5485,`
 `0xa56a, 0xb54b, 0x8528, 0x9509, 0xe5ee, 0xf5cf, 0xc5ac, 0xd58d,`
 `0x3653, 0x2672, 0x1611, 0x0630, 0x76d7, 0x66f6, 0x5695, 0x46b4,`
 `0xb75b, 0xa77a, 0x9719, 0x8738, 0xf7df, 0xe7fe, 0xd79d, 0xc7bc,`
 `0x48c4, 0x58e5, 0x6886, 0x78a7, 0x0840, 0x1861, 0x2802, 0x3823,`
 `0xc9cc, 0xd9ed, 0xe98e, 0xf9af, 0x8948, 0x9969, 0xa90a, 0xb92b,`
 `0x5af5, 0x4ad4, 0x7ab7, 0x6a96, 0x1a71, 0x0a50, 0x3a33, 0x2a12,`
 `0xdbfd, 0xcbdc, 0xfbbf, 0xeb9e, 0x9b79, 0x8b58, 0xbb3b, 0xab1a,`
 `0x6ca6, 0x7c87, 0x4ce4, 0x5cc5, 0x2c22, 0x3c03, 0x0c60, 0x1c41,`
 `0xedae, 0xfd8f, 0xcdec, 0xddcd, 0xad2a, 0xbd0b, 0x8d68, 0x9d49,`
 `0x7e97, 0x6eb6, 0x5ed5, 0x4ef4, 0x3e13, 0x2e32, 0x1e51, 0x0e70,`
 `0xff9f, 0xefbe, 0xdfdd, 0xcffc, 0xbf1b, 0xaf3a, 0x9f59, 0x8f78,`
 `0x9188, 0x81a9, 0xb1ca, 0xa1eb, 0xd10c, 0xc12d, 0xf14e, 0xe16f,`
 `0x1080, 0x00a1, 0x30c2, 0x20e3, 0x5004, 0x4025, 0x7046, 0x6067,`
 `0x83b9, 0x9398, 0xa3fb, 0xb3da, 0xc33d, 0xd31c, 0xe37f, 0xf35e,`
 `0x02b1, 0x1290, 0x22f3, 0x32d2, 0x4235, 0x5214, 0x6277, 0x7256,`
 `0xb5ea, 0xa5cb, 0x95a8, 0x8589, 0xf56e, 0xe54f, 0xd52c, 0xc50d,`
 `0x34e2, 0x24c3, 0x14a0, 0x0481, 0x7466, 0x6447, 0x5424, 0x4405,`
 `0xa7db, 0xb7fa, 0x8799, 0x97b8, 0xe75f, 0xf77e, 0xc71d, 0xd73c,`
 `0x26d3, 0x36f2, 0x0691, 0x16b0, 0x6657, 0x7676, 0x4615, 0x5634,`
 `0xd94c, 0xc96d, 0xf90e, 0xe92f, 0x99c8, 0x89e9, 0xb98a, 0xa9ab,`
 `0x5844, 0x4865, 0x7806, 0x6827, 0x18c0, 0x08e1, 0x3882, 0x28a3,`
 `0xcb7d, 0xdb5c, 0xeb3f, 0xfb1e, 0x8bf9, 0x9bd8, 0xabbb, 0xbb9a,`
 `0x4a75, 0x5a54, 0x6a37, 0x7a16, 0x0af1, 0x1ad0, 0x2ab3, 0x3a92,`
 `0xfd2e, 0xed0f, 0xdd6c, 0xcd4d, 0xbdaa, 0xad8b, 0x9de8, 0x8dc9,`
 `0x7c26, 0x6c07, 0x5c64, 0x4c45, 0x3ca2, 0x2c83, 0x1ce0, 0x0cc1,`
 `0xef1f, 0xff3e, 0xcf5d, 0xdf7c, 0xaf9b, 0xbfba, 0x8fd9, 0x9ff8,`
 `0x6e17, 0x7e36, 0x4e55, 0x5e74, 0x2e93, 0x3eb2, 0x0ed1, 0x1ef0`
 `};`

`crc=0;`

 `while(len--!=0) {`

 `da=(uchar) (crc/256); /* 以 8 位二进制数的形式暂存 CRC 的高 8 位 */`

 `crc<<=8; /* 左移 8 位，相当于 CRC 的低 8 位乘以 2^8 */`

 `crc^=crc_ta[da^*ptr]; /* 高 8 位和当前字节相加后再查表求 CRC ，再加上以前的 CRC */`

 `ptr++;`

 `}`

 `return(crc);`

`}`


按字节求CRC时，由于采用了查表法，大大提高了计算速度。但对于广泛运用的8位微处理器，代码空间有限，对于要求256个CRC余式表（共512字节的内存）已经显得捉襟见肘了，但CRC 的计算速度又不可以太慢，因此再介绍下面一种按半字节求CRC的算法。

**按半字节计算 CRC**

同样道理，对于一个二进制序列数可以按字节表示为式(5-1)，其中Bn(X)为半个字节(共4位)。

![image](https://github.com/SmallRunPig/WiKi/assets/138548373/d4f0e956-c4c0-4949-a346-72ef49a7f982)

求此二进制序列数的 CRC 码时，先乘以2^16后（既左移16位），再除以多项式G(X)，所得的余数既是所要求的 CRC 码。如式(5-2)所示：

![image](https://github.com/SmallRunPig/WiKi/assets/138548373/faff520a-dc5e-4f7f-a797-a64ab95fb1c3)

其中Qn(X)为整数，Rn(X)为16位二进制余数。将式(5-3)代入式(5-2)得：

![image](https://github.com/SmallRunPig/WiKi/assets/138548373/5b0e8a69-cbde-434f-b600-29fa37e14912)

其中RnH4(X)是Rn(X)的高4位，RnL12(X)是Rn(X)的低 12 位。将式（5-5）代入式（5-4），经整理后得：

![image](https://github.com/SmallRunPig/WiKi/assets/138548373/dfcd1bb9-8693-4f80-83bd-ad405da7b6e3)

其中Qn-1(X)为整数，Rn-1(X)为16位二进制余数。将式(5-7)代入式(5-6)，如上类推，最后得：

![image](https://github.com/SmallRunPig/WiKi/assets/138548373/dd9fe2bb-cae0-4e89-a1e9-6ee90742d3fc)

很显然，十六位二进制数R0(X)既是我们要求的CRC码。

式(5-7)是编写按字节计算CRC程序的关键，它说明计算本字节后的 CRC 码等于上一字节 CRC码的低12位左移4位后，再加上上一字节余式CRC右移4位（也既取高4位）和本字节之和后所求得的CRC码，如果我们把4位二进制序列数的CRC全部计算出来，放在一个表里，采用查表法，每个字节算两次（半字节算一次），可以在速度和内存空间取得均衡。由此不难理解下面按半字节求CRC码的C语言程序。*ptr指向发送缓冲区的首字节，len是要发送的总字节数，CRC余式表是按0x11021多项式求出的。

`unsigned cal_crc(unsigned char *ptr, unsigned char len) {`

 `unsigned int crc;`

 `unsigned char da;`

 `unsigned int crc_ta[16]={ /* CRC 余式表 */`

 `0x0000,0x1021,0x2042,0x3063,0x4084,0x50a5,0x60c6,0x70e7,`
`0x8108,0x9129,0xa14a,0xb16b,0xc18c,0xd1ad,0xe1ce,0xf1ef,`
 `}`

 `crc=0;`

 `while(len--!=0) {`

 `da=((uchar)(crc/256))/16; /* 暂存 CRC 的高四位 */`

 `crc<<=4; /* CRC 右移 4 位，相当于取 CRC 的低 12 位）*/`

 `crc^=crc_ta[da^(*ptr/16)]; /* CRC 的高 4 位和本字节的前半字节相加后查表计算 CRC，然后加上上一次 CRC 的余数 */`
 
 `da=((uchar)(crc/256))/16; /* 暂存 CRC 的高 4 位 */`

 `crc<<=4; /* CRC 右移 4 位， 相当于 CRC 的低 12 位） */`

 `crc^=crc_ta[da^(*ptr&0x0f)]; /* CRC 的高 4 位和本字节的后半字节相加后查表计算CRC，然后再加上上一次 CRC 的余数 */`
 
 `ptr++;`
 
 `}`

 `return(crc);`

 `}`

以上介绍的三种求CRC的程序，按位求法速度较慢，但占用最小的内存空间；按字节查表求CRC 的方法速度较快，但占用较大的内存；按半字节查表求 CRC 的方法是前两者的均衡，即不会占用太多的内存，同时速度又不至于太慢，比较适合8位小内存的单片机的应用场合。
对于高性能CPU场景，软算实现一般采用按字节查表法；为了进一步提升性能，有些芯片厂商会在指令集支持CRC汇编算法（CRC指令是intel在SSE4.2中加入），通过硬件计算提升效率，一般硬算的性能是软算的十倍之多。

参考：<CRC算法原理及C语言实现>







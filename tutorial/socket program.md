# [Socket 编程](https://blog.csdn.net/m0_37947204/article/details/80489431)

## 1. socket的简介

**TCP通信的基本步骤**

服务端：socket---bind---listen---while(1){---accept---recv---send---close---}---close 客户端：socket----------------------------------connect---send---recv-----------------close

```c++
//需要包含的头文件
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <unistd.h>
#include <string.h>
#include <stdio.h>
#include <stdlib.h>
```



1. **什么是socket**
   在计算机通信领域，socket 被翻译为“套接字”，它是计算机之间进行通信的一种约定或一种方式。通过 socket 这种约定，一台计算机可以接收其他计算机的数据，也可以向其他计算机发送数据。socket 的典型应用就是 Web 服务器和浏览器：浏览器获取用户输入的URL，向服务器发起请求，服务器分析接收到的URL，将对应的网页内容返回给浏览器，浏览器再经过解析和渲染，就将文字、图片、视频等元素呈现给用户。

2. **数据传输方式**
   计算机之间有很多数据传输方式，各有优缺点，常用的有两种：**SOCK_STREAM** 和 **SOCK_DGRAM**。

1)**SOCK_STREAM** 表示面向连接的数据传输方式。数据可以准确无误地到达另一台计算机，如果损坏或丢失，可以重新发送，但效率相对较慢。常见的 http 协议就使用 SOCK_STREAM 传输数据，因为要确保数据的正确性，否则网页不能正常解析。

2)**SOCK_DGRAM** 表示无连接的数据传输方式。计算机只管传输数据，不作数据校验，如果数据在传输中损坏，或者没有到达另一台计算机，是没有办法补救的。也就是说，数据错了就错了，无法重传。因为 SOCK_DGRAM 所做的校验工作少，所以效率比 SOCK_STREAM 高。

QQ 视频聊天和语音聊天就使用 SOCK_DGRAM 传输数据，因为首先要保证通信的效率，尽量减小延迟，而数据的正确性是次要的，即使丢失很小的一部分数据，视频和音频也可以正常解析，最多出现噪点或杂音，不会对通信质量有实质的影响。

### 1.1 linux下socket程序的演示

演示了 Linux 下的代码，server.cpp 是服务器端代码，client.cpp 是客户端代码，要实现的功能是：客户端从服务器读取一个字符串并打印出来。
服务器端代码 server.cpp：

```c++
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>
#include <netinet/in.h>
int main()
{
    //创建套接字
    int serv_sock = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
    //将套接字和IP、端口绑定
    struct sockaddr_in serv_addr;
    memset(&serv_addr, 0, sizeof(serv_addr));  //每个字节都用0填充
    serv_addr.sin_family = AF_INET;  //使用IPv4地址
    serv_addr.sin_addr.s_addr = inet_addr("127.0.0.1");  //具体的IP地址
    serv_addr.sin_port = htons(1234);  //端口
    bind(serv_sock, (struct sockaddr*)&serv_addr, sizeof(serv_addr));
    //进入监听状态，等待用户发起请求
    listen(serv_sock, 20);
    //接收客户端请求
    struct sockaddr_in clnt_addr;
    socklen_t clnt_addr_size = sizeof(clnt_addr);
    int clnt_sock = accept(serv_sock, (struct sockaddr*)&clnt_addr, &clnt_addr_size);
    //向客户端发送数据
    char str[] = "Hello World!";
    write(clnt_sock, str, sizeof(str));
	//关闭套接字
	close(clnt_sock);
	close(serv_sock);
	return 0;
}
```
客户端代码 client.cpp：

```c++
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>
int main()
{
    //创建套接字
    int sock = socket(AF_INET, SOCK_STREAM, 0);
    //向服务器（特定的IP和端口）发起请求
    struct sockaddr_in serv_addr;
    memset(&serv_addr, 0, sizeof(serv_addr));  //每个字节都用0填充
    serv_addr.sin_family = AF_INET;  //使用IPv4地址
    serv_addr.sin_addr.s_addr = inet_addr("127.0.0.1");  //inet_addr()用来将IP地址字符串转换成网络所使用的二进制数字，如果为INADDR_ANY，这表示服务器自动填充本机IP地址。
    serv_addr.sin_port = htons(1234);  //端口
    connect(sock, (struct sockaddr*)&serv_addr, sizeof(serv_addr));
	//读取服务器传回的数据
	char buffer[40];
	read(sock, buffer, sizeof(buffer)-1);
	printf("Message form server: %s\n", buffer);
	//关闭套接字
	close(sock);
	return 0;
}
```
先编译 server.cpp 并运行：

```
robot@robot:~/test/socket$ g++ server.cpp -o server
robot@robot:~/test/socket$./server
```

正常情况下，程序运行到 accept() 函数就会被阻塞，等待客户端发起请求。
接下来编译 client.cpp 并运行：

    robot@robot:~/test/socket$ g++ client.cpp -o client
    robot@robot:~/test/socket$ ./client
    Message form server: Hello World!

client 运行后，通过 **connect()** 函数向 server 发起**请求**，处于监听状态的 server 被激活，执行 **accept() 函数**，**接受**客户端的请求，然后执行 **write()** 函数向 client **传回数据**。client 接收到传回的数据后，connect() 就运行结束了，然后使用 **read()** 将**数据读取**出来。
需要注意的是：
1) server 只接受一次 client 请求，当 server 向 client 传回数据后，程序就运行结束了。如果想再次接收到服务器的数据，必须再次运行 server，所以这是一个非常简陋的 socket 程序，不能够一直接受客户端的请求。
2) 上面的源文件后缀为.cpp，是C++代码，所以要用g++命令来编译。

## 2 tcp服务端编程

### 2.1 .使用socket()函数创建套接字

**socket函数**功能：生成一个套接口描述符 原型：int socket(int domain,int type,int protocol); 参数： domain{ AFINET：Ipv4网络协议 AFINET6：IPv6网络协议} type｛tcp：SOCKSTREAM udp：SOCKDGRAM} protocol 指定socket所使用的传输协议编号，常用的协议有：IPPROTOTCP、IPPROTOUDP、IPPROTOSCTP、IPPROTOTIPC等，他们分别对应TCP协议、UDP协议、STCP协议、TIPC协议，当protocol默认为0时，则根据type参数的值，自动选择协议类型； 返回值：成功则返回套接口描述符，失败返回-1。

```c++
int sfd = socket(AF_INET, SOCK_STREAM, 0);
if(sfd == -1)
{
    perror("socket");
    exit(-1);
}
```

在Linux下创建 socket

```c++
int socket(int af, int type, int protocol);
```

1) af 为**地址族**（Address Family），也就是 **IP 地址类型**，常用的有 AF_INET 和 AF_INET6。AF 是“Address Family”的简写，INET是“Inetnet”的简写。AF_INET 表示 IPv4 地址，例如 127.0.0.1；AF_INET6 表示 IPv6 地址，例如 1030::C9B4:FF12:48AA:1A2B。

大家需要记住127.0.0.1，它是一个特殊IP地址，表示本机地址，后面的教程会经常用到。
2) type 为**数据传输方式**，常用的有 SOCK_STREAM 和 SOCK_DGRAM
3) protocol 表示**传输协议**，常用的有 IPPROTO_TCP 和 IPPTOTO_UDP，分别表示 TCP 传输协议和 UDP 传输协议。

### 2.2 bind()函数

socket() 函数用来创建套接字，确定套接字的各种属性，然后服务器端要用 bind() 函数将套接字与特定的IP地址和端口绑定起来，只有这样，流经该IP地址和端口的数据才能交给套接字处理；而客户端要用 connect() 函数建立连接。

bind()函数功能：用来绑定一个端口号和IP地址，使套接口与指定的端口号和IP地址相关联。 原型：``` int bind(int sockfd,struct  sockaddr * myaddr,int addrlen); ```参数：`` sockfd``为前面socket的返回值 ``addrlen  sockaddr``的结构体长度。通常是计算``sizeof(struct sockaddr)``; ``myaddr``为结构体指针变量 对于不同的socket  domain定义了一个通用的数据结构:

```c++
//此结构体不常用
{
    unsigned short int sa_family; //调用socket（）时的domain参数，即AF_INET值。    
    char sa_data[14]; //最多使用14个字符长度
};
//此sockaddr结构会因使用不同的socket domain而有不同结构定义， 例如使用AF_INET domain，其socketaddr结构定义便为:
struct sockaddr_in  //常用的结构体
{
    unsigned short int sin_family; //即为sa_family AF_INET    
    uint16_t sin_port; //为使用的port编号
    struct in_addr sin_addr; //为IP 地址
    unsigned char sin_zero[8]; //未使用
};
struct in_addr
{
    uint32_t s_addr;
};
```

返回值：成功则返回0，失败返回-1，并设置errno，最常见的errno有以下两种：

- EACCES,被绑定的地址是受保护的地址，仅超级用户能够访问，比如如果绑定在1-1023端口的时候，就会报该错误。
- EADDRINUSE，被绑定的地址正在使用中，比如将socket绑定在一个处于TIME_WAIT状态的socket地址。

常用实例:

```c++
struct sockaddr_in my_addr; //定义结构体变量
memset(&my_addr, 0, sizeof(struct sockaddr)); //将结构体清空
//或bzero(&my_addr, sizeof(struct sockaddr));
my_addr.sin_family = AF_INET; //表示采用Ipv4网络协议
my_addr.sin_port = htons(8888); //表示端口号为8888，通常是大于1024的一个值。
//htons()用来将参数指定的16位hostshort转换成网络字符顺序
my_addr.sin_addr.s_addr = inet_addr("192.168.0.101"); // //inet_addr()用来将IP地址字符串转换成网络所使用的二进制数字，如果为INADDR_ANY，这表示服务器自动填充本机IP地址。
if(bind(sfd, (struct sockaddr*)&my_str, sizeof(struct socketaddr)) == -1)
{
    perror("bind");close(sfd);exit(-1);
}
/*通过将my_addr.sin_port置为0，函数会自动为你选择一个未占用的端口来使用。同样，通过将my_addr.sin_addr.s_addr置为INADDR_ANY，系统会自动填入本机IP地址*/
```



```c++
int bind(int sock, struct sockaddr *addr, socklen_t addrlen);  
```

sock 为 socket 文件描述符，addr 为 sockaddr 结构体变量的指针，addrlen 为 addr 变量的大小，可由 sizeof() 计算得出。

返回值：成功则返回0，失败返回-1，并设置errno，最常见的errno有以下两种：

- EACCES,被绑定的地址是受保护的地址，仅超级用户能够访问，比如如果绑定在1-1023端口的时候，就会报该错误。
- EADDRINUSE，被绑定的地址正在使用中，比如将socket绑定在一个处于TIME_WAIT状态的socket地址。


下面的代码，将创建的套接字与IP地址 127.0.0.1、端口 1234 绑定：

```c++
//创建套接字
int serv_sock = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
//创建sockaddr_in结构体变量
struct sockaddr_in serv_addr;
memset(&serv_addr, 0, sizeof(serv_addr));  //每个字节都用0填充
serv_addr.sin_family = AF_INET;  //使用IPv4地址
serv_addr.sin_addr.s_addr = inet_addr("127.0.0.1");  //具体的IP地址
serv_addr.sin_port = htons(1234);  //端口
//将套接字和IP、端口绑定
bind(serv_sock, (struct sockaddr*)&serv_addr, sizeof(serv_addr));
```

**注意：如果myaddr.sinaddr.saddr = htonl(INADDRANY)时，INADDRANY就是指定地址为0.0.0.0的地址，它其实是表示不确定地址，一般是用于多网卡的机器上，也就是有多个IP地址，如果设置了INADDRANY，那么根据端口号，无论连接哪个IP地址，都是可以连接成功的。**
       

### 2.3.使用listen()和accept()函数

#### 2.3.1 **listen() 函数**

功能：使服务器的这个端口和IP处于监听状态，等待网络中某一客户机的连接请求。如果客户端有连接请求，端口就会接受这个连接。 原型：int  listen(int sockfd, int backlog); 参数： sockfd为前面socket的返回值.即sfd  backlog指定同时能处理的最大连接要求，通常为10或者5。 最大值可设至128 返回值：成功则返回0，失败返回-1 

对于服务器端程序，使用 bind() 绑定套接字后，还需要使用 listen() 函数让套接字进入被动监听状态，再调用 accept() 函数，就可以随时响应客户端的请求了。
**listen() 函数**，通过 listen() 函数可以让套接字进入被动监听状态，它的原型为：

```c++
int listen(int sock, int backlog); 
//sock 为需要进入监听状态的套接字，backlog 为请求队列的最大长度。
```

所谓被动监听，是指当没有客户端请求时，套接字处于“睡眠”状态，只有当接收到客户端请求时，套接字才会被“唤醒”来响应请求。
**请求队列**
当套接字正在处理客户端请求时，如果有新的请求进来，套接字是没法处理的，只能把它放进缓冲区，待当前请求处理完毕后，再从缓冲区中读取出来处理。如果不断有新的请求进来，它们就按照先后顺序在缓冲区中排队，直到缓冲区满。这个缓冲区，就称为请求队列（Request Queue）。

缓冲区的长度（能存放多少个客户端请求）可以通过 listen() 函数的 backlog 参数指定，但究竟为多少并没有什么标准，可以根据你的需求来定，并发量小的话可以是10或者20。

如果将 backlog 的值设置为 SOMAXCONN，就由系统来决定请求队列长度，这个值一般比较大，可能是几百，或者更多。

当请求队列满时，就不再接收新的请求，对于 Linux，客户端会收到 ECONNREFUSED 错误

**注意：listen() 只是让套接字处于监听状态，并没有接收请求。接收请求需要使用 accept() 函数。**

##### 2.3.2 **accept() 函数**

**功能**：接受远程计算机的连接请求，建立起与客户机之间的通信连接。服务器处于监听状态时，如果某时刻获得客户机的连接请求，此时并不是立即处理这个请求，而是将这个请求放在等待队列中，当系统空闲时再处理客户机的连接请求。当accept函数接受一个连接时，会返回一个新的socket标识符，以后的数据传输和读取就要通过这个新的socket编号来处理，原来参数中的socket也可以继续使用，继续监听其它客户机的连接请求。

原型：int accept(int s,struct sockaddr * addr,int * addrlen); 

参数： s为前面socket的返回值，即sfd addr为结构体指针变量，和bind的结构体是同种类型的，系统会把远程主机的信息（远程主机的地址和端口号信息）保存到这个指针所指的结构体中。 addrlen表示结构体的长度，为整型指针 

返回值：成功则返回新的文件描述符new_fd，失败返回-1 

**accept() 函数**，当套接字处于监听状态时，可以通过 accept() 函数来接收客户端请求。它的原型为：

```c++
int accept(int sock, struct sockaddr *addr, socklen_t *addrlen); 
//它的参数与 listen() 和 connect() 是相同的：sock 为服务器端套接字，addr 为 sockaddr_in 结构体变量，addrlen 为参数 addr 的长度，可由 sizeof() 求得。
```

accept() 返回一个新的套接字来和客户端通信，addr 保存了客户端的IP地址和端口号，而 sock 是服务器端的套接字，大家注意区分。后面和客户端通信时，要使用这个新生成的套接字，而不是原来服务器端的套接字。

最后需要说明的是：listen() 只是让套接字进入监听状态，并没有真正接收客户端请求，listen() 后面的代码会继续执行，直到遇到 accept()。accept() 会阻塞程序执行（后面代码不能被执行），直到有新的请求到来。

### 2.4 **recv函数**

功能：接收远端主机传来的数据，并把数据存到由参数buf 指向的内存空间 
原型：int recv(int sockfd,void *buf,int len,unsigned int flags); 
参数：sockfd为前面accept的返回值.即new_fd，也就是新的套接字。 buf表示缓冲区 len表示缓冲区的长度 flags通常为0 
返回值：1. \>0 成功，返回实际接收到的字符数； 

​				2. =0 连接关闭，说明recv在等待接收数据时网络中断了； 

​				3. -1 表示出错；

```c++
char buf[512] = {0};
if(recv(new_fd, buf, sizeof(buf), 0) == -1)
{
    perror("recv");
    close(new_fd);
    close(sfd);
    exit(-1);
}
puts(buf); 
```



**注意：read函数返回值不一样，大于0 是返回字节数，等于0是读到文件末尾了，小于0则表示出现了错误，如果错误为EINTR说明是由中断引起的，如果是ECONNNERST则表示网络连接出现了问题。**

### 2.5 **send函数**

功能：发送数据给指定的远端主机 

原型：int send(int s,const void * msg,int len,unsigned int flags); 

参数：s为前面accept的返回值.即new_fd msg一般为常量字符串 len表示长度 flags通常为0 

返回值： >0 成功，返回实际传送出去的字符数，可能会少于你所指定的发送长度； =0 连接关闭，网络中断了； -1 表示出错；

```c++
if(send(new_fd, "hello", 6, 0) == -1)
{
    perror("send");
    close(new_fd);
    close(sfd);
    exit(-1);
}
```

### 2.6 **close函数**

功能：当使用完文件后若已不再需要则可使用close()关闭该文件，并且close()会让数据写回磁盘，并释放该文件所占用的资源 

原型：int close(int fd); 

参数：fd为前面的sfd,newfd 

返回值：若文件顺利关闭则返回0，发生错误时返回-1 常用实例：close(newfd); close(sfd); 

**注意：在多进程并发服务器中，父子进程共享套接字，有多少个进程共享该套接字，该套接字就有多少个引用计数，此时其中一个进程调用close只是关闭了当前进程的这个文件描述符，但并没有发生四次挥手，直到这个套接字的引用计数为0时，才会发生四次挥手**

### 2.7 **sockatmark函数**

功能：判断sockfd是否处于带外标记，即判断下一个读取的数据是否含有带外数据，若含有，则调用带MSGOOB标志的recv来读取带外数据 原型：int sockatmark(int sockfd); 参数：fd为前面的sfd,newfd 返回值：返回1则说明下一个数据时带外数据，若返回0，则不是

## 3. tcp客户端编程

### connect函数

功能：用来请求连接远程服务器，将参数sockfd 的socket 连至参数servaddr 指定的服务器IP和端口号上去。 原型：int connect (int sockfd,struct sockaddr * servaddr,int addrlen); 参数：sockfdà为前面socket的返回值，即sfd serv_addrà为结构体指针变量，存储着远程服务器的IP与端口号信息。 addrlenà表示结构体变量的长度 返回值：成功则返回0，失败返回-1 常用实例：

```c++
struct sockaddr_in seraddr;//请求连接服务器
memset(&seraddr, 0, sizeof(struct sockaddr));
eraddr.sin_family = AF_INET;
seraddr.sin_port = htons(8888); //服务器的端口号
seraddr.sin_addr.s_addr = inet_addr("192.168.0.101"); //服务器的ip
if(connect(sfd, (struct sockaddr*)&seraddr, sizeof(struct sockaddr)) == -1)
{
    perror("connect");close(sfd);exit(-1);
}
```

将上面的头文件以及各个函数中的代码全部拷贝就可以形成一个完整的例子，此处省略。  还可以不写客户端程序，使用telnet远程登录来检测我们的服务器端程序。比如我们的服务器程序在监听8888端口，我们可以用telnet  192.168.0.101 8888来查看服务端的状况

## 4. 协议的选择

- 对数据要求高可靠性的应用需选择TCP协议，如验证、密码字段的传送都是不允许出错的，而对数据的可靠性要求不那么高的应用可选择UDP传送；
- TCP协议在传送过程中要使用三次握手、重传确认等手段来保证数据传输的可靠性。使用TCP协议会有较大的时延，因此不适合对实时性要求较高的应用，如VOIP、视频监控等。相反，UDP协议则在这些应用中能发挥很好的作用；
- 由于TCP协议的提出主要是解决网络的可靠性问题，它通过各种机制来减少错误发生的概率。因此，在网络状况不是很好的情况下需选用TCP协议（如在广域网等情况），但是若在网络状况很好的情况下（如局域网等）就不需要再采用TCP协议，而建议选择UDP协议来减少网络负荷；



## 5. setsockopt和getsockopt

### 5.1 **函数原型**

```c++
#include <sys/types.h >
#include <sys/socket.h>
int setsockopt(int sockfd, int level, int optname, const void *optval, socklen_t optlen);
```

- **sockfd**：标识一个套接口的描述字
- **level**：选项定义的层次；支持SOLSOCKET、IPPROTOTCP、IPPROTOIP和IPPROTOIPV6， 如果想要在套接字层面上进行配置，则将此项设置为SOL_SOCKET
- **optname**：需设置的选项，而有部分选项需在listen/connect调用前设置才有效，这部分选项如下：SODEBUG、SODONTROUTE、SOKEEPALIVE、SOLINGER、SOOOBINLINE、SORCVBUF、SORCVLOWAT、SOSNDBUF、SOSNDLOWAT、TCPMAXSEG、TCP_NODELAY
- **optval**：对于**getsockopt()**，指向返回选项值的缓冲。对于setsockopt()，指向包含新选项值的缓冲。
- **optlen**：对于**getsockopt()**，作为入口参数时，选项值的最大长度。作为出口参数时，选项值的实际长度。对于setsockopt()，现选项的长度。

### 5.2 使用场景

(1) 如果在已经处于 ESTABLISHED状态下的socket(一般由端口号和标志符区分）调用close(socket)（一般不会立即关闭而经历TIME_WAIT的过程）后想继续重用该socket：**注意：必须在调用bind函数之前设置SO_REUSEADDR选项。**

```c++
int reuse=1;
setsockopt(s,SOL_SOCKET ,SO_REUSEADDR,(const char*)& reuse,sizeof(int));
```

(2)如果要已经处于连接状态的soket在调用close(socket)后强制关闭，不经历TIME_WAIT的过程：

```c++
int reuse=0;
setsockopt(s,SOL_SOCKET ,SO_REUSEADDR,(const char*)& reuse,sizeof(int));
```

(3)在send(),recv()过程中有时由于网络状况等原因，发收不能预期进行,而设置收发时限：

```c++
int nNetTimeout=1000; // 1秒
// 发送时限
setsockopt(socket，SOL_S0CKET, SO_SNDTIMEO，(char *)&nNetTimeout,sizeof(int));
// 接收时限
setsockopt(socket，SOL_S0CKET, SO_RCVTIMEO，(char *)&nNetTimeout,sizeof(int));     
```

(4)在send()的时候，返回的是实际发送出去的字节(同步)或发送到socket缓冲区的字节(异步),系统默认的状态发送和接收一次为8688字节(约为8.5K)；在实际的过程中发送数据和接收数据量比较大，可以设置socket缓冲区，而避免了send(),recv()不断的循环收发：

```c++
// 接收缓冲区
int nRecvBuf=32*1024; // 设置为32K
setsockopt(s,SOL_SOCKET,SO_RCVBUF,(const char*)&nRecvBuf,sizeof(int));
// 发送缓冲区
int nSendBuf=32*1024; // 设置为32K
setsockopt(s,SOL_SOCKET,SO_SNDBUF,(const char*)&nSendBuf,sizeof(int));    
```

**注意：并不是说你设置的多大，系统就会设置多大，系统一般会将我们设置的缓冲区大小加倍，并且不得小于tcp的接收缓冲区和发送缓冲区设置的默认最小值。** **注意：TCP有发送缓冲区和接收缓冲区，但是UDP因为是不可靠的，它没有确认重传机制，不保存应用程序数据的副本，所以是没有发送缓冲区的，但是UDP有接收缓冲区。**

(5)如果在发送数据时，希望不经历由系统缓冲区到socket缓冲区的拷贝而影响程序的性能：

```c++
int nZero=0;
setsockopt(socket，SOL_SOCKET,SO_SNDBUF，(char *)&nZero,sizeof(int));    
```

(6)同上在recv()完成上述功能(默认情况是将socket缓冲区的内容拷贝到系统缓冲区)：

```c++
int nZero=0;
setsockopt(socket，SOL_SOCKET,SO_RCVBUF，(char *)&nZero,sizeof(int));    
```

(7)一般在发送UDP数据报的时候，希望该socket发送的数据具有广播特性：

```c++
int bBroadcast = 1;
setsockopt(s, SOL_SOCKET, SO_BROADCAST, (const char*)&bBroadcast, sizeof(int));     
```

(8)设置存活检测

```c++
int opt = 1;
if (setsockopt (m_nSock, SOL_SOCKET, SO_KEEPALIVE, &opt, sizeof(int)) == -1)
{
    return 0;
} 
```

(9)延迟接收 实际上就是当接收到第一个数据之后，才会创建连接。对于像http这类非交互式的服务器，这个很有意义，可以防御空连接攻击。

```c++
int val = 5;
setsockopt(fd, SOL_TCP, TCP_DEFER_ACCEPT, &val, sizeof(val));
```

打开这个功能后，内核在val时间之类还没有收到数据，不会继续唤醒进程，而是直接丢弃连接。 从三次握手上讲，就是设置这个状态之后，就算完成了三次握手，服务器socket状态也不是ESTABLISHED，而依然是 SYN_RCVD，不会去接收数据。

具体应用示例：

```markdown
1. closesocket（一般不会立即关闭而经历TIME_WAIT的过程）后想继续重用该socket：
BOOL bReuseaddr=TRUE;
setsockopt (s,SOL_SOCKET ,SO_REUSEADDR,(const char*)&bReuseaddr,sizeof(BOOL));

2. 如果要已经处于连接状态的soket在调用closesocket后强制关闭，不经历
TIME_WAIT的过程：
BOOL bDontLinger = FALSE;
setsockopt (s,SOL_SOCKET,SO_DONTLINGER,(const char*)&bDontLinger,sizeof(BOOL));

3. 在send(),recv()过程中有时由于网络状况等原因，发收不能预期进行,而设置收发时限：
int nNetTimeout=1000;//1秒
//发送时限
setsockopt (socket，SOL_S0CKET,SO_SNDTIMEO，(char *)&nNetTimeout,sizeof(int));
//接收时限
setsockopt (socket，SOL_S0CKET,SO_RCVTIMEO，(char *)&nNetTimeout,sizeof(int));

4. 在send()的时候，返回的是实际发送出去的字节(同步)或发送到socket缓冲区的字节
(异步);系统默认的状态发送和接收一次为8688字节(约为8.5K)；在实际的过程中发送数据
和接收数据量比较大，可以设置socket缓冲区，而避免了send(),recv()不断的循环收发：
// 接收缓冲区
int nRecvBuf=32*1024;//设置为32K
setsockopt (s,SOL_SOCKET,SO_RCVBUF,(const char*)&nRecvBuf,sizeof(int));
//发送缓冲区
int nSendBuf=32*1024;//设置为32K
setsockopt (s,SOL_SOCKET,SO_SNDBUF,(const char*)&nSendBuf,sizeof(int));

5. 如果在发送数据的时，希望不经历由系统缓冲区到socket缓冲区的拷贝而影响
程序的性能：
int nZero=0;
setsockopt (socket，SOL_S0CKET,SO_SNDBUF，(char *)&nZero,sizeof(nZero));

6. 同上在recv()完成上述功能(默认情况是将socket缓冲区的内容拷贝到系统缓冲区)：
int nZero=0;
setsockopt (socket，SOL_S0CKET,SO_RCVBUF，(char *)&nZero,sizeof(int));

7. 一般在发送UDP数据报的时候，希望该socket发送的数据具有广播特性：
BOOL bBroadcast=TRUE;
setsockopt (s,SOL_SOCKET,SO_BROADCAST,(const char*)&bBroadcast,sizeof(BOOL));

8. 在client连接服务器过程中，如果处于非阻塞模式下的socket在connect()的过程中可
以设置connect()延时,直到accpet()被呼叫(本函数设置只有在非阻塞的过程中有显著的
作用，在阻塞的函数调用中作用不大)
BOOL bConditionalAccept=TRUE;
setsockopt (s,SOL_SOCKET,SO_CONDITIONAL_ACCEPT,(const char*)&bConditionalAccept,sizeof(BOOL));

9 . 如果在发送数据的过程中(send()没有完成，还有数据没发送)而调用了closesocket(),以前我们
一般采取的措施是"从容关闭"shutdown(s,SD_BOTH),但是数据是肯定丢失了，如何设置让程序满足具体
应用的要求(即让没发完的数据发送出去后在关闭socket)？
struct linger {
u_short l_onoff;
u_short l_linger;
};
linger m_sLinger;
m_sLinger.l_onoff=1;//(在closesocket()调用,但是还有数据没发送完毕的时候容许逗留)
// 如果m_sLinger.l_onoff=0;则功能和2.)作用相同;
m_sLinger.l_linger=5;//(容许逗留的时间为5秒)
setsockopt (s,SOL_SOCKET,SO_LINGER,(const char*)&m_sLinger,sizeof(linger));
```

### 5.3 getsockopt

功能：获取一个套接字的选项

函数原型

```c++
int getsockopt(int socket, int level, int option_name, void *restrict option_value, socklen_t *restrict option_len);
```

  参数含义：

```markdown
socket：文件描述符
level：协议层次
            SOL_SOCKET 套接字层次
            IPPROTO_IP ip层次
            IPPROTO_TCP TCP层次
option_name：选项的名称（套接字层次）
            SO_BROADCAST 是否允许发送广播信息
            SO_REUSEADDR 是否允许重复使用本地地址
           	SO_SNDBUF 获取发送缓冲区长度
           	SO_RCVBUF 获取接收缓冲区长度   
			SO_RCVTIMEO 获取接收超时时间
       		SO_SNDTIMEO 获取发送超时时间
option_value：获取到的选项的值
option_len：value的长度
```
 返回值：

```markdown
成功：0
失败：-1
```

## 6. 如何将socket设置成非阻塞的，非阻塞socket与阻塞的socket在收发数据上的区别

### 6.1 生成socket时设置

1. socket函数创建socket默认是阻塞的，也可以增加选项将socket设置为非阻塞的：

```c++
int s = socket(AF_INET, SOCK_STREAM | SOCK_NONBLOCK, IPPROTO_TCP);
```

## 6.2 . 使用fcntl设置

- 将socket设置为非阻塞的

```c++
if ((nFlags = fcntl (nSock, F_GETFL, 0)) < 0)
    return 0;
nFlags = nFlags | O_NONBLOCK;
if (fcntl (nSock, F_SETFL, nFlags) < 0)
    return 0;
```

### 6.3 将socket设置为阻塞的

```c++
if ((nFlags = fcntl (nSock, F_GETFL, 0)) < 0)
    return 0;
nFlags = nFlags & (~O_NONBLOCK);
if (fcntl (nSock, F_SETFL, nFlags) < 0)
    return 0;
```

 非阻塞和阻塞在收发数据时有什么区别

### 6.4 发送时的区别

#### 6.4.1 TCP发送(即send函数)

- send函数在阻塞模式下，会等待所有数据都被拷贝到发送缓冲区才会返回，也就是说，阻塞模式下，send函数返回值必定是参数中发送长度的大小；
- send函数在非阻塞模式下，会立即返回，但是会尽可能的多拷贝数据到缓冲区，但不保证全部拷贝后返回，因此非阻塞模式下，send函数返回值可能比参数中发送长度小，而如果缓冲区满了的话，就会立即返回；

#### 6.4..2 UDP发送(即sendto函数)

即使在阻塞模式下，sendto也不会阻塞，因为UDP并没有真正的发送缓冲区，它所做的只是将应用缓冲区数据拷贝给下层协议栈，加上UDP头、IP头等，实际是不存在阻塞的，非阻塞模式也一样。

### 6.5 接收时的区别

#### 6.5.1 TCP接收(即recv函数)

- 在阻塞模式下， recv将会阻塞，直到缓冲区里有至少一个字节才返回，当没有数据到来时，recv会一直阻塞或者直到超时，不会返回；
- 在非阻塞模式下， recv不会阻塞，如果缓冲区里有任何一个字节，都会立即返回， 而如果没有数据，则返回错误WSAEWOULDBLOCK;

#### 6.5.2 UDP接收(即recvfrom函数)

- 在阻塞模式下，recvfrom将会阻塞，直到缓冲区里有一个完整UDP数据包才会返回；
- 在非阻塞模式下，recvfrom函数会立即返回， 如果缓冲区有一个完整数据包，就会返回数据报大小，如果没有数据，也是返回错误WSAEWOULDBLOCK;





### 7.socket数据的接收和发送

Linux下数据的接收和发送，Linux 不区分套接字文件和普通文件，使用 write() 可以向套接字中写入数据，使用 read() 可以从套接字中读取数据。

前面我们说过，两台计算机之间的通信相当于两个套接字之间的通信，在服务器端用 write() 向套接字写入数据，客户端就能收到，然后再使用 read() 从套接字中读取出来，就完成了一次通信。
**write() 的原型为：**

```c++
ssize_t write(int fd, const void *buf, size_t nbytes);
//fd 为要写入的文件的描述符，buf 为要写入的数据的缓冲区地址，nbytes 为要写入的数据的字节数。
```

write() 函数会将缓冲区 buf 中的 nbytes 个字节写入文件 fd，成功则返回写入的字节数，失败则返回 -1。
**read() 的原型为：**

```c++
ssize_t read(int fd, void *buf, size_t nbytes);
//fd 为要读取的文件的描述符，buf 为要接收数据的缓冲区地址，nbytes 为要读取的数据的字节数。
```

read() 函数会从 fd 文件中读取 nbytes 个字节并保存到缓冲区 buf，成功则返回读取到的字节数（但遇到文件结尾则返回0），失败则返回 -1。

### 8.socket缓冲区以及阻塞模式

**socket缓冲区**
每个 socket 被创建后，都会分配两个缓冲区，输入缓冲区和输出缓冲区。

write()/send() 并不立即向网络中传输数据，而是先将数据写入缓冲区中，再由TCP协议将数据从缓冲区发送到目标机器。一旦将数据写入到缓冲区，函数就可以成功返回，不管它们有没有到达目标机器，也不管它们何时被发送到网络，这些都是TCP协议负责的事情。

TCP协议独立于 write()/send() 函数，数据有可能刚被写入缓冲区就发送到网络，也可能在缓冲区中不断积压，多次写入的数据被一次性发送到网络，这取决于当时的网络情况、当前线程是否空闲等诸多因素，不由程序员控制。

read()/recv() 函数也是如此，也从输入缓冲区中读取数据，而不是直接从网络中读取。
![这里写图片描述](https://img-blog.csdn.net/20180528234331238?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L20wXzM3OTQ3MjA0/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)
这些I/O缓冲区特性可整理如下：

    （1）I/O缓冲区在每个TCP套接字中单独存在；
    （2）I/O缓冲区在创建套接字时自动生成；
    （3）即使关闭套接字也会继续传送输出缓冲区中遗留的数据；
    （4）关闭套接字将丢失输入缓冲区中的数据。

输入输出缓冲区的默认大小一般都是 8K，可以通过 getsockopt() 函数获取：

```c++
unsigned optVal;
int optLen = sizeof(int);
getsockopt(servSock, SOL_SOCKET, SO_SNDBUF, (char*)&optVal, &optLen);
printf("Buffer length: %d\n", optVal);
```

阻塞模式
对于TCP套接字（默认情况下），当使用 write()/send() 发送数据时：

    1) 首先会检查缓冲区，如果缓冲区的可用空间长度小于要发送的数据，那么 write()/send() 会被阻塞（暂停执行），直到缓冲区中的数据被发送到目标机器，腾出足够的空间，才唤醒 write()/send() 函数继续写入数据。
    2) 如果TCP协议正在向网络发送数据，那么输出缓冲区会被锁定，不允许写入，write()/send() 也会被阻塞，直到数据发送完毕缓冲区解锁，write()/send() 才会被唤醒。
    3) 如果要写入的数据大于缓冲区的最大长度，那么将分批写入。
    4) 直到所有数据被写入缓冲区 write()/send() 才能返回。

当使用 read()/recv() 读取数据时：

    1) 首先会检查缓冲区，如果缓冲区中有数据，那么就读取，否则函数会被阻塞，直到网络上有数据到来。
    2) 如果要读取的数据长度小于缓冲区中的数据长度，那么就不能一次性将缓冲区中的所有数据读出，剩余数据将不断积压，直到有 read()/recv() 函数再次读取。
    3) 直到读取到数据后 read()/recv() 函数才会返回，否则就一直被阻塞。

这就是TCP套接字的阻塞模式。所谓阻塞，就是上一步动作没有完成，下一步动作将暂停，直到上一步动作完成后才能继续，以保持同步性。

TCP套接字默认情况下是阻塞模式

### 9.TCP的粘包问题以及数据的无边界性

https://blog.csdn.net/m0_37947204/article/details/80490512

### 10.TCP数据报结构以及三次握手（图解）

TCP（Transmission Control Protocol，传输控制协议）是一种面向连接的、可靠的、基于字节流的通信协议，数据在传输前要建立连接，传输完毕后还要断开连接。

客户端在收发数据前要使用 connect() 函数和服务器建立连接。建立连接的目的是保证IP地址、端口、物理链路等正确无误，为数据的传输开辟通道。

TCP建立连接时要传输三个数据包，俗称三次握手（Three-way Handshaking）。可以形象的比喻为下面的对话：

    [Shake 1] 套接字A：“你好，套接字B，我这里有数据要传送给你，建立连接吧。”
    [Shake 2] 套接字B：“好的，我这边已准备就绪。”
    [Shake 3] 套接字A：“谢谢你受理我的请求。

TCP数据报结构
我们先来看一下TCP数据报的结构：

![这里写图片描述](https://img-blog.csdn.net/20180529001000428?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L20wXzM3OTQ3MjA0/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)
带阴影的几个字段需要重点说明一下：

    1) 序号：Seq（Sequence Number）序号占32位，用来标识从计算机A发送到计算机B的数据包的序号，计算机发送数据时对此进行标记。
    
    2) 确认号：Ack（Acknowledge Number）确认号占32位，客户端和服务器端都可以发送，Ack = Seq + 1。
    
    3) 标志位：每个标志位占用1Bit，共有6个，分别为 URG、ACK、PSH、RST、SYN、FIN，具体含义如下：

```
（1）URG：紧急指针（urgent pointer）有效。
（2）ACK：确认序号有效。
（3）PSH：接收方应该尽快将这个报文交给应用层。
（4）RST：重置连接。
（5）SYN：建立一个新连接。
（6）FIN：断开一个连接。
```

连接的建立（三次握手）
使用 connect() 建立连接时，客户端和服务器端会相互发送三个数据包，请看下图：
![这里写图片描述](https://img-blog.csdn.net/20180529001324885?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L20wXzM3OTQ3MjA0/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)
客户端调用 socket() 函数创建套接字后，因为没有建立连接，所以套接字处于CLOSED状态；服务器端调用 listen() 函数后，套接字进入LISTEN状态，开始监听客户端请求。
这个时候，客户端开始发起请求：
1) 当客户端调用 connect() 函数后，TCP协议会组建一个数据包，并设置 SYN 标志位，表示该数据包是用来建立同步连接的。同时生成一个随机数字 1000，填充"序号（Seq)”字段，表示该数据包的序号。完成这些工作，开始向服务器端发送数据包，客户端就进入了SYN-SEND状态。

2) 服务器端收到数据包，检测到已经设置了 SYN 标志位，就知道这是客户端发来的建立连接的“请求包”。服务器端也会组建一个数据包，并设置 SYN 和 ACK 标志位，SYN 表示该数据包用来建立连接，ACK 用来确认收到了刚才客户端发送的数据包。

服务器生成一个随机数 2000，填充“序号（Seq）”字段。2000 和客户端数据包没有关系。

服务器将客户端数据包序号（1000）加1，得到1001，并用这个数字填充“确认号（Ack）”字段。

服务器将数据包发出，进入SYN-RECV状态。

3) 客户端收到数据包，检测到已经设置了 SYN 和 ACK 标志位，就知道这是服务器发来的“确认包”。客户端会检测“确认号（Ack）”字段，看它的值是否为 1000+1，如果是就说明连接建立成功。

接下来，客户端会继续组建数据包，并设置 ACK 标志位，表示客户端正确接收了服务器发来的“确认包”。同时，将刚才服务器发来的数据包序号（2000）加1，得到 2001，并用这个数字来填充“确认号（Ack）”字段。

客户端将数据包发出，进入ESTABLISED状态，表示连接已经成功建立。

4) 服务器端收到数据包，检测到已经设置了 ACK 标志位，就知道这是客户端发来的“确认包”。服务器会检测“确认号（Ack）”字段，看它的值是否为 2000+1，如果是就说明连接建立成功，服务器进入ESTABLISED状态。

至此，客户端和服务器都进入了ESTABLISED状态，连接建立成功，接下来就可以收发数据了。
9.TCP四次握手断开连接（图解）

建立连接非常重要，它是数据正确传输的前提；断开连接同样重要，它让计算机释放不再使用的资源。如果连接不能正常断开，不仅会造成数据传输错误，还会导致套接字不能关闭，持续占用资源，如果并发量高，服务器压力堪忧。

建立连接需要三次握手，断开连接需要四次握手，可以形象的比喻为下面的对话：

    [Shake 1] 套接字A：“任务处理完毕，我希望断开连接。”
    [Shake 2] 套接字B：“哦，是吗？请稍等，我准备一下。”
    等待片刻后……
    [Shake 3] 套接字B：“我准备好了，可以断开连接了。”
    [Shake 4] 套接字A：“好的，谢谢合作。”

下图演示了客户端主动断开连接的场景：
![这里写图片描述](https://img-blog.csdn.net/20180529001837204?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L20wXzM3OTQ3MjA0/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)
建立连接后，客户端和服务器都处于ESTABLISED状态。这时，客户端发起断开连接的请求：
1) 客户端调用 close() 函数后，向服务器发送 FIN 数据包，进入FIN_WAIT_1状态。FIN 是 Finish 的缩写，表示完成任务需要断开连接。

2) 服务器收到数据包后，检测到设置了 FIN 标志位，知道要断开连接，于是向客户端发送“确认包”，进入CLOSE_WAIT状态。

注意：服务器收到请求后并不是立即断开连接，而是先向客户端发送“确认包”，告诉它我知道了，我需要准备一下才能断开连接。

3) 客户端收到“确认包”后进入FIN_WAIT_2状态，等待服务器准备完毕后再次发送数据包。

4) 等待片刻后，服务器准备完毕，可以断开连接，于是再主动向客户端发送 FIN 包，告诉它我准备好了，断开连接吧。然后进入LAST_ACK状态。

5) 客户端收到服务器的 FIN 包后，再向服务器发送 ACK 包，告诉它你断开连接吧。然后进入TIME_WAIT状态。

6) 服务器收到客户端的 ACK 包后，就断开连接，关闭套接字，进入CLOSED状态。
关于 TIME_WAIT 状态的说明
客户端最后一次发送 ACK包后进入 TIME_WAIT 状态，而不是直接进入 CLOSED 状态关闭连接，这是为什么呢？

TCP 是面向连接的传输方式，必须保证数据能够正确到达目标机器，不能丢失或出错，而网络是不稳定的，随时可能会毁坏数据，所以机器A每次向机器B发送数据包后，都要求机器B”确认“，回传ACK包，告诉机器A我收到了，这样机器A才能知道数据传送成功了。如果机器B没有回传ACK包，机器A会重新发送，直到机器B回传ACK包。

客户端最后一次向服务器回传ACK包时，有可能会因为网络问题导致服务器收不到，服务器会再次发送 FIN 包，如果这时客户端完全关闭了连接，那么服务器无论如何也收不到ACK包了，所以客户端需要等待片刻、确认对方收到ACK包后才能进入CLOSED状态。那么，要等待多久呢？

数据包在网络中是有生存时间的，超过这个时间还未到达目标主机就会被丢弃，并通知源主机。这称为报文最大生存时间（MSL，Maximum Segment Lifetime）。TIME_WAIT 要等待 2MSL 才会进入 CLOSED 状态。ACK 包到达服务器需要 MSL 时间，服务器重传 FIN 包也需要 MSL 时间，2MSL 是数据包往返的最大时间，如果 2MSL 后还未收到服务器重传的 FIN 包，就说明服务器已经收到了 ACK 包。

### 11 其他相关函数解释

#### 11.1 优雅的断开连接–shutdown()

close()/closesocket()和shutdown()的区别
确切地说，close() / closesocket() 用来关闭套接字，将套接字描述符（或句柄）从内存清除，之后再也不能使用该套接字，与C语言中的 fclose() 类似。应用程序关闭套接字后，与该套接字相关的连接和缓存也失去了意义，TCP协议会自动触发关闭连接的操作。

shutdown() 用来关闭连接，而不是套接字，不管调用多少次 shutdown()，套接字依然存在，直到调用 close() / closesocket() 将套接字从内存清除。

调用 close()/closesocket() 关闭套接字时，或调用 shutdown() 关闭输出流时，都会向对方发送 FIN 包。FIN 包表示数据传输完毕，计算机收到 FIN 包就知道不会再有数据传送过来了。

默认情况下，close()/closesocket() 会立即向网络中发送FIN包，不管输出缓冲区中是否还有数据，而shutdown() 会等输出缓冲区中的数据传输完毕再发送FIN包。也就意味着，调用 close()/closesocket() 将丢失输出缓冲区中的数据，而调用 shutdown() 不会。



#### 11.2 新型网路地址转化函数inet_pton和inet_ntop


这两个函数是随IPv6出现的函数，对于IPv4地址和IPv6地址都适用，函数中p和n分别代表表达（presentation)和数值（numeric)。地址的表达格式通常是ASCII字符串，数值格式则是存放到套接字地址结构的二进制值。

```c++
#include <arpe/inet.h>
int inet_pton(int family, const char *strptr, void *addrptr);     //将点分十进制的ip地址转化为用于网络传输的数值格式
        返回值：若成功则为1，若输入不是有效的表达式则为0，若出错则为-1

const char * inet_ntop(int family, const void *addrptr, char *strptr, size_t len);     //将数值格式转化为点分十进制的ip地址格式
```

（1）这两个函数的family参数既可以是AF_INET（ipv4）也可以是AF_INET6（ipv6）。如果，以不被支持的地址族作为family参数，这两个函数都返回一个错误，并将errno置为EAFNOSUPPORT.

（2）第一个函数尝试转换由strptr指针所指向的字符串，并通过addrptr指针存放二进制结果，若成功则返回值为1，否则如果所指定的family而言输入字符串不是有效的表达式格式，那么返回值为0.

（3）inet_ntop进行相反的转换，从数值格式（addrptr）转换到表达式（strptr)。inet_ntop函数的strptr参数不可以是一个空指针。调用者必须为目标存储单元分配内存并指定其大小，调用成功时，这个指针就是该函数的返回值。len参数是目标存储单元的大小，以免该函数溢出其调用者的缓冲区。如果len太小，不足以容纳表达式结果，那么返回一个空指针，并置为errno为ENOSPC。

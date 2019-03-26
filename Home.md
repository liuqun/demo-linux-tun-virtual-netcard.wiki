# Linux manual pages
在终端中使用下列命令查看Linux C函数手册页:
- `man 2 open`
```
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <unistd.h>

open("/dev/net/tun", O_RDWR);
```
- `man netdevice`
```
#include <sys/ioctl.h>
#include <net/if.h>

DESCRIPTION
       This  man page describes the sockets interface which is used to config‐
       ure network devices.

       Linux supports some standard ioctls to configure network devices.  They
       can be used on any socket's file descriptor regardless of the family or
       type.  Most of them pass an ifreq structure:

           struct ifreq {
           // ...
           }
```

# Other documents
Linux内核文档提供了一小段Tun/Tap用户层样例代码
- https://www.kernel.org/doc/Documentation/networking/tuntap.txt

## 一套完整的capabilities机制要求:
1. For all privileged operations, the kernel must check whether the thread has the required capability in its effective set.
2. The kernel must provide system calls allowing a thread's capability sets to be changed and retrieved.
3. The filesystem must support attaching capabilities to an executable file, so that a process gains those capabilities when the file is executed.

*Before kernel 2.6.24, only the first two of these requirements are met; since kernel 2.6.24, all three requirements are met.*
* 通过fork()出来的child，继承parent的capability sets.
* 通过_/proc/sys/kernel/cap_last_cap_可以查看系统kernel支持的最大capabilities
* 通过_/proc/pid/status_可以查看当前进程的capabilities

## Thread capability与File capability与File的关系：
*下面会围绕这一关系展开讨论。*
```
P'(ambient)     = (file is privileged) ? 0 : P(ambient)

P'(permitted)   = (P(inheritable) & F(inheritable)) |
                    (F(permitted) & P(bounding)) | P'(ambient)
                    
P'(effective)   = F(effective) ? P'(permitted) : P'(ambient)

P'(inheritable) = P(inheritable)    [i.e., unchanged]

P'(bounding)    = P(bounding)       [i.e., unchanged]

where:
P()   denotes the value of a thread capability set before the execve()
P'()  denotes the value of a thread capability set after the execve()
F()   denotes a file capability set
```

*File capability*
- kernel 2.6.24之后，支持通过[setcap()](http://man7.org/linux/man-pages/man8/setcap.8.html)来设定file的capability。
- file的capability sets存储在extended attribute named security.capability [xattr](http://man7.org/linux/man-pages/man7/xattr.7.html)
- 写extended attribute 需要CAP_SETFCAP 
- capabilityfile capabilities会在以下场景中被忽略：
    - file set-user-ID and set-group-ID bits are ignored,例如：     
        - 文件系统mount时，设置了nosuid      
        - process被ptraced
    - kernel was booted with the no_file_caps option.  

*Note：*  
- user ID非0的process在执行完execve()之后，它的permitted and effective sets将被清除。

## Permitted
- Permitted是effective的超集。
- Permitted是inheritable的超集，如果thread的effective capability set中没有CAP_SETPCAP。
- 如果P (permitted) drop a capability，除了下面的2个方法，它将无法再得到那个capability
```
void showCap(pid_t pid)                                                               
{                                                                                     
    cap_t caps = cap_get_pid(pid);                                                    
    ssize_t y = 0;                                                                    
    printf("The pid %d was give capabilities %s\n",pid, cap_to_text(caps, &y));       
    fflush(0);                                                                        
    cap_free(caps);                                                                   
}                                                                                     
                                                                                      
void setProcessCap1(pid_t pid)                                                        
{                                                                                     
    cap_t caps = cap_init();                                                          
    cap_value_t capList[2] ={CAP_SYS_ADMIN, CAP_SETPCAP};                             
    unsigned num_caps = 2;                                                            
                                                                                      
    cap_set_flag(caps, CAP_EFFECTIVE, num_caps, capList, CAP_SET);                    
    cap_set_flag(caps, CAP_PERMITTED, num_caps, capList, CAP_SET);                    
    //cap_set_flag(caps, CAP_PERMITTED, s_capFullNum, s_capFullList, CAP_SET);        
    //cap_set_flag(caps, CAP_INHERITABLE, num_caps, capList, CAP_SET);                
                                                                                      
    if (cap_set_proc(caps)) {                                                         
        perror("capset()");                                                           
    }                                                                                 
    cap_free(caps);                                                                   
}                                                                                     
                                                                                      
void setProcessCap2(pid_t pid)                                                        
{                                                                                     
    cap_t caps = cap_init();                                                          
    cap_value_t capList[3] ={CAP_SYS_ADMIN, CAP_SETPCAP, CAP_NET_ADMIN};              
    unsigned num_caps = 3;                                                            
                                                                                      
    cap_set_flag(caps, CAP_EFFECTIVE, num_caps, capList, CAP_SET);                    
    cap_set_flag(caps, CAP_PERMITTED, num_caps, capList, CAP_SET);                    
    //cap_set_flag(caps, CAP_INHERITABLE, num_caps, capList, CAP_SET);                
                                                                                      
    if (cap_set_proc(caps)) {                                                         
        perror("capset()");                                                           
    }                                                                                 
    cap_free(caps);                                                                   
}

int main()                             
{    
    /* left CAP_SYS_ADMIN and CAP_SETPCAP only, drop others */
     setProcessCap1(getpid());          
     showCap(getpid());                 
     printf("\n");       
     /* reacquire CAP_NET_ADMIN, but this must be failed */
     setProcessCap2(getpid());          
     showCap(getpid());                 
                                        
     return 0;                          
}                                                                                                        
```
> sudo ./main   

```
The pid 136 was give capabilities = cap_setpcap,cap_sys_admin+eip

capset(): Invalid argument    
The pid 136 was give capabilities = cap_setpcap,cap_sys_admin+eip
```
#### 1. execve()一个set-user-ID-root program.

```
int main()                        
{                                 
    showCap(getpid());            
    execve("./Robb", NULL, NULL); 
                                  
    return 0;                     
}                                 

// Robb.c
 int main (int argc, char** argv) 
 {                                
     printf("in Robb\n");         
     showCap(getpid());           
     return 0;                    
 }                                
```
> sudo chown root:root Robb           
sudo chmod 4777 Robb    
-rwsrwxrwx 1 root   root   13736 May  2 15:14 Robb*     
./main  

```
The pid 422 was give capabilities =         
in Robb      
The pid 422 was give capabilities =  cap_chown,cap_dac_override,cap_dac_read_search,cap_fowner,cap_fsetid,cap_kill,cap_setgid,cap_setuid,cap_setpcap,cap_linux_immutable,cap_net_bind_service,cap_net_broadcast,cap_net_admin,cap_net_raw,cap_ipc_lock,cap_ipc_owner,cap_sys_module,cap_sys_rawio,cap_sys_chroot,cap_sys_ptrace,cap_sys_pacct,cap_sys_admin,cap_sys_boot,cap_sys_nice,cap_sys_resource,cap_sys_time,cap_sys_tty_config,cap_mknod,cap_lease,cap_audit_write,cap_audit_control,cap_setfcap,cap_mac_override,cap_mac_admin,cap_syslog,cap_wake_alarm,cap_block_suspend+ep
```

#### 2. execve()一个file，此file带有这个capability. 
这句话说明，如果F(Permitted) enable, 无论P(Permitted)是什么，execve()之后，P'(Permitted)将获得F(Permitted)。
```
int main()                        
{                                 
    showCap(getpid());            
    execve("./Robb", NULL, NULL); 
                                  
    return 0;                     
}                                 

// Robb.c
 int main (int argc, char** argv) 
 {                                
     printf("in Robb\n");         
     showCap(getpid());           
     return 0;                    
 }                                
```
> sudo setcap cap_sys_admin+eip Robb                
> getcap Robb              
> Robb = cap_sys_admin+eip              
> ./main

```
The pid 456 was give capabilities =
in Robb
The pid 456 was give capabilities = cap_sys_admin+ep
```

## Inheritable
    P'(inheritable) = P(inheritable)    [i.e., unchanged]
- root user execve()之后，P'(inheritable)会保留P(inheritable)的值。  
```
 int main()                              
 {                                       
     setProcessCap1(getpid());           
     showCap(getpid());                  
                                         
     execve("./Robb", NULL, NULL);       
                                         
     return 0;                           
 }   
 
 // Robb.c
 int main (int argc, char** argv)   
{                                  
    printf("in Robb\n");           
    showCap(getpid());             
    return 0;                      
}                                  
```
> sudo ./main      

```
The pid 297 was give capabilities = cap_setpcap,cap_sys_admin+eip         
in Robb            
The pid 297 was give capabilities = cap_setpcap,cap_sys_admin+eip cap_chown,cap_dac_override,cap_dac_read_search,cap_fowner,cap_fsetid,cap_kill,cap_setgid,cap_setuid,cap_linux_immutable,cap_net_bind_service,cap_net_broadcast,cap_net_admin,cap_net_raw,cap_ipc_lock,cap_ipc_owner,cap_sys_module,cap_sys_rawio,cap_sys_chroot,cap_sys_ptrace,cap_sys_pacct,cap_sys_boot,cap_sys_nice,cap_sys_resource,cap_sys_time,cap_sys_tty_config,cap_mknod,cap_lease,cap_audit_write,cap_audit_control,cap_setfcap,cap_mac_override,cap_mac_admin,cap_syslog,cap_wake_alarm,cap_block_suspend+ep
```

- 非root user execve()之后，P'(inheritable)不会保留P(inheritable)的值，因为非root user的P(inheritable)一定是0，所以何来保留之说。
```
// mian.c
int main()                             
 {                                      
     showCap(getpid());                 
     execve("./Robb", NULL, NULL);      
                                        
     return 0;                          
 } 
 
 //Robb.c
 int main (int argc, char** argv)  
 {                                 
     printf("in Robb\n");          
     showCap(getpid());            
                                   
     execve("./Arya", NULL, NULL); 
     return 0;                     
 }   
 
 //Arya.c
 int main (int argc, char** argv)  
 {                                 
     printf("in Arya\n");          
     showCap(getpid());            
     return 0;                     
 }                                 
```
> sudo setcap cap_sys_admin+epi Robb         
getcap Robb                
Robb = cap_sys_admin+eip    
./main

```
The pid 400 was give capabilities = 
in Robb 
The pid 400 was give capabilities = cap_sys_admin+ep    
in Arya 
The pid 400 was give capabilities = 
```
- P(inheritable) & F(inheritable), 这一结果将决定在execve()之后，哪个inheritable set可以加到P'(permitted).    
```
    P'(permitted)   = (P(inheritable) & F(inheritable)) |
                    (F(permitted) & P(bounding)) | P'(ambient)
```

# Effective
This is the set of capabilities used by the kernel to perform permission checks for the thread.

    P'(effective)   = F(effective) ? P'(permitted) : P'(ambient)

- F(permitted)和F(effective)有capability A，在execve()后，P'(permitted)和P'(effective)也会有capability A
```
sudo setcap cap_sys_admin+ep Robb
```
> ./main  
> pid = 308, id = 1000, gid = 1000  
> The pid 308 was give capabilities =  
> The file ./Robb was give capabilities = cap_sys_admin+ep  
> in Robb  
> The pid 308 was give capabilities = cap_sys_admin+ep 

- F(effective)有capability A，在execve()后，P'(permitted)和P'(effective)都不会有capability A
```
sudo setcap cap_sys_admin+e Robb
```
> ./main  
> pid = 311, id = 1000, gid = 1000  
> The pid 311 was give capabilities =  
> The file ./Robb was give capabilities =  
> in Robb  
> The pid 311 was give capabilities =  

- F(permitted)有capability A，在execve()后，P'(permitted)会有capability A
```
sudo setcap cap_sys_admin+p Robb
```
> ./main  
> pid = 314, id = 1000, gid = 1000  
> The pid 314 was give capabilities =  
> The file ./Robb was give capabilities = cap_sys_admin+p  
> in Robb  
> The pid 314 was give capabilities = cap_sys_admin+p  

**以上3点内容，也呼应了前面讲的：无论P(Permitted)是什么，execve()之后，P'(Permitted)将获得F(Permitted)。**====

## Bounding 
用来限制thread通过execve() file获取capabilities的机制： 
- process执行完execve()，P'(permitted)会取决于P(bounding) &(与) F(permitted)的值。
>       P'(permitted) = (P(inheritable) & F(inheritable)) | (F(permitted) & P(bounding)) | P'(ambient)  

- 从Linux 2.6.25开始，P(bounding)将是process通过capset()添加P(inheritable)的超集，如果P(bounding)里没有capability A, P(inheritable)是不可能将capability A add进来的。 而且不论F(permitted)与F(inheritable)的值是什么，execve()之后，P'(permitted)也不会获得capability A. 参考下面代码：
```
/* cap.c */
void setFileCap(char* pFile)                                            
{                                                                       
    if(!pFile) {                                                        
        printf("pFile is null");                                        
        return;                                                         
    }                                                                   
                                                                        
    cap_t caps = cap_init();                                            
    cap_value_t capList[2] ={ CAP_NET_ADMIN, CAP_SETPCAP} ;             
    unsigned num_caps = 2;                                              
                                                                        
    cap_set_flag(caps, CAP_EFFECTIVE, num_caps, capList, CAP_SET);      
    cap_set_flag(caps, CAP_INHERITABLE, num_caps, capList, CAP_SET);    
    cap_set_flag(caps, CAP_PERMITTED, num_caps, capList, CAP_SET);      
                                                                        
    if (cap_set_file(pFile,caps)) {                                     
        perror("capset()");                                             
        return;                                                         
    }                                                                   
    cap_free(caps);                                                     
}   

void showFileCap(char* pFile)                                                       
{                                                                                   
    if(!pFile) {                                                                    
        printf("pFile is null");                                                    
        return;                                                                     
    }                                                                               
                                                                                    
    cap_t caps = cap_get_file(pFile);                                               
    ssize_t y = 0;                                                                  
    printf("The file %s was give capabilities %s\n",pFile, cap_to_text(caps, &y));  
    fflush(0);                                                                      
    cap_free(caps);                                                                 
}  

 void setProcessCap2(pid_t pid)                                         
 {                                                                      
     cap_t caps = cap_init();                                           
     cap_value_t capList[1] ={CAP_NET_ADMIN};                           
     unsigned num_caps = 1;                                             
                                                                        
     //cap_set_flag(caps, CAP_EFFECTIVE, num_caps, capList, CAP_SET);   
     //cap_set_flag(caps, CAP_PERMITTED, num_caps, capList, CAP_SET);   
     cap_set_flag(caps, CAP_INHERITABLE, num_caps, capList, CAP_SET);   
                                                                        
     if (cap_set_proc(caps)) {                                          
         perror("capset()");                                            
     }                                                                  
     cap_free(caps);                                                    
 }                                                                      
                                                                        
/* Robb.c -- set file main and Arya capabilities:CAP_NET_ADMIN, CAP_SETPCAP */
 int main (int argc, char** argv)      
 {                                     
     printf("in Robb\n");              
                                       
     char *pFile = "./main";           
                                       
     setFileCap(pFile);                
     showFileCap(pFile);               
                                       
     pFile = "./Arya";                 
     setFileCap(pFile);                
     showFileCap(pFile);               
                                       
     return 0;                         
 }                                     
                                       
// main.c
int main()                                                        
{                                                                 
    showCap(getpid());                                            
    /* drop capability CAP_NET_ADMIN */                                                         
    cap_value_t cap = CAP_NET_ADMIN;                              
    int res = cap_get_bound(cap);                                 
    printf("get bound cap for %d, result = %d\n", cap, res);      
    if (-1 == cap_drop_bound(cap)) {                              
        perror("set bound: ");                                    
    }                                                             
    res = cap_get_bound(cap);                                     
    printf("get bound cap for %d, result = %d\n", cap, res);      
    showCap(getpid());                                            
    /* set P(inheritable) CAP_NET_ADMIN, this must be failed */  
    setProcessCap2(getpid());                                     
    showCap(getpid());                                            
                                                                  
    execve("./Arya", NULL, NULL);                                 
                                                                  
    return 0;                                                     
}                                                                 
// Arya.c
int main (int argc, char** argv)     
{                                    
    printf("in Arya\n");             
    showCap(getpid());               
    return 0;                        
}                                    
```
> sudo ./Robb
```
in Robb
The file ./main was give capabilities = cap_setpcap,cap_net_admin+eip
The file ./Arya was give capabilities = cap_setpcap,cap_net_admin+eip
```
> ./main   
```
The pid 122 was give capabilities = cap_setpcap,cap_net_admin+ep
get bound cap for 12, result = 1
get bound cap for 12, result = 0
The pid 122 was give capabilities = cap_setpcap,cap_net_admin+ep
capset(): Invalid argument
The pid 122 was give capabilities = cap_setpcap,cap_net_admin+ep
in Arya
The pid 122 was give capabilities = cap_setpcap+ep
```

- P(bounding)可以掩盖F(permitted)，但不会掩盖P(inheritable)，如果P(inheritable)有capability A,但P(bounding)没有A，那么它依然可以通过execve()一个有F(inheritable) A的file来取得P'(permitted) A。参考如下代码：
```
// main.c
void setProcessCap1(pid_t pid)                                                  
{                                                                               
    cap_t caps = cap_init();                                                    
    cap_value_t capList[1] ={CAP_SETPCAP};                                      
    unsigned num_caps = 1;                                                      
                                                                                
    cap_set_flag(caps, CAP_EFFECTIVE, num_caps, capList, CAP_SET);              
    cap_set_flag(caps, CAP_PERMITTED, num_caps, capList, CAP_SET);              
    cap_set_flag(caps, CAP_INHERITABLE, num_caps, capList, CAP_SET);            
    //cap_set_flag(caps, CAP_PERMITTED, s_capFullNum, s_capFullList, CAP_SET);  
                                                                                
    if (cap_set_proc(caps)) {                                                   
        perror("capset()");                                                     
    }                                                                           
    cap_free(caps);                                                             
}                                                                               

int main()                                                       
{   
    setProcessCap1(getpid());                                                              
    showCap(getpid());                                           
                                                                 
    cap_value_t cap = CAP_SETPCAP;                               
    int res = cap_get_bound(cap);                                
    printf("get bound cap for %d, result = %d\n", cap, res);     
    if (-1 == cap_drop_bound(cap)) {                             
        perror("set bound: ");                                   
    }                                                            
    res = cap_get_bound(cap);                                    
    printf("get bound cap for %d, result = %d\n", cap, res);     
                                                                 
    showCap(getpid());                                           
                                                                 
    execve("./Arya", NULL, NULL);                                
                                                                 
    return 0;                                                    
}         

// Arya.c
int main (int argc, char** argv)     
{                                    
    printf("in Arya\n");             
    showCap(getpid());               
    return 0;                        
}                                    
```
> sudo setcap cap_setpcap+epi main  // 给可执行文件main set cap_setpcap capability  
> sudo setcap cap_setpcap+epi Arya  // 给可执行文件Arya set cap_setpcap capability  
> ./main   
```
The pid 558 was give capabilities = cap_setpcap+eip
get bound cap for 8, result = 1
get bound cap for 8, result = 0
The pid 558 was give capabilities = cap_setpcap+eip
in Arya
The pid 558 was give capabilities = cap_setpcap+eip
```
- cap_get_bound()：取得process是否支持某个capability  
- cap_drop_bound()：丢弃process某个capability,需要CAP_SETPCAP capability才可以调用成功.
- ==一旦丢弃，无法再取得。==
- capability bounding set会通过fork()继承父进程。
- capability bounding set在execve()后会保留。
- 只有file capabilities被编译到kernel中时，丢弃capability bounding set才有效，Linux 2.6.33之前， kernel需要通过配置CONFIG_SECURITY_FILE_CAPABILITIES才可以支持file capabilities，Linux 2.6.33之后，CONFIG_SECURITY_FILE_CAPABILITIES被删除，file capabilities默认被编译到kernel中。
- file capabilities被编译到kernel中，init进程的capability bounding set的值全是enable的。
- file capabilities未被编译到kernel中，init进程启动时，capability bounding set的值除了CAP_SETPCAP全是enable的.

## Ambient
*since Linux 4.3*
- P(ambient)在非root user情况下，经过execve()之后，得到保留。如果capability A 不在P(permitted)和P(inheritable)中，那么capability A也不会在P(ambient)中。
- P(ambient)可以通过[prctl()](http://man7.org/linux/man-pages/man2/prctl.2.html)修改，或者通过cap_set_ambient()修改，cap_get_ambient()来获取。CAP_AMBIENT_SUPPORTED()可以判断kernel是否支持ambient capabilities 。 如果P(permitted)和P(inheritable)中的capabilities被删除，P(ambient)相应的capabilities也会自动被删除。
- 在execve()之后，P(ambient)可以被添加到P(permitted)和P(effective)中，但如果执行程序的时候因为suid/sgid而改变了uid/gid，或者file自身有capabilities，那么P(ambient)将被清除。
由于我的环境里CAP_AMBIENT_SUPPORTED() = 0，所以不支持ambient capabilities。那么开头的公式可以简化为：
```
    P'(permitted)   = (P(inheritable) & F(inheritable)) |
                    (F(permitted) & P(bounding))
                    
    P'(effective)   = F(effective) ? P'(permitted) : 0

    P'(inheritable) = P(inheritable)    [i.e., unchanged]

    P'(bounding)    = P(bounding)       [i.e., unchanged]
```

## capability与uid
#### capability与uid = root
- 如果ruid或者euid为root，那么F(inheritable)，F(permitted)被认为全是enable。因此，当root process或者
file的suid为root的情况下，
```
    P'(permitted)   = (P(inheritable) & F(inheritable)) |
                    (F(permitted) & P(bounding)) | P'(ambient)
    
    P'(effective)   = F(effective) ? P'(permitted) : P'(ambient)
```
可以被简化为（P(ambient)不支持，所以可以忽略）：
```
P'(permitted)   = P(inheritable) | P(bounding)

P'(effective)   = P'(permitted)
```
#### capability与uid = non root
- 如果ruid or euid or suid之前为0，之后全被改为非0，那么，all capabilities are cleared from the permitted, effective, and ambient capability sets，参考下面代码：
```
 int main()                                                               
 {                                                                        
     uid_t ruid, euid, suid;                                              
                                                                          
     showCap(getpid());                                                   
                                                                          
     if(0 > setreuid(1000, 1000)) {                                       
         perror("setreuid : ");                                           
     }                                                                    
                                                                          
     if(0 > getresuid(&ruid, &euid, &suid)) {                             
         perror("setreuid : ");                                           
         return 0;                                                        
     }                                                                    
                                                                          
     printf("ruid = %d, euid = %d, suid = %d\n", ruid, euid, suid);       
                                                                          
     showCap(getpid());                                                   
     pause();                                                             
                                                                          
     return 0;                                                            
 }                                                                        
```
> sudo ./main
```
The pid 213 was give capabilities =ep /* 由于升级libcap到2.33,如果all capabilities情况下，只print =ep */
ruid = 1000, euid = 1000, suid = 1000
The pid 213 was give capabilities =
```
- 如果euid从0变为非0，P(effective)将被clear。参考下面代码：
```
 int main()                                                             
 {                                                                      
     uid_t ruid, euid, suid;                                            
                                                                        
     showCap(getpid());                                                 
                                                                        
     if(0 > setreuid(0, 1000)) {                                        
         perror("setreuid : ");                                         
     }                                                                  
                                                                        
     if(0 > getresuid(&ruid, &euid, &suid)) {                           
         perror("setreuid : ");                                         
         return 0;                                                      
     }                                                                  
                                                                        
     printf("ruid = %d, euid = %d, suid = %d\n", ruid, euid, suid);     
                                                                        
     showCap(getpid());                                                 
     pause();                                                           
                                                                        
     return 0;                                                          
 }                                                                      
```
> sudo ./main
```
The pid 228 was give capabilities =ep
ruid = 0, euid = 1000, suid = 1000
The pid 228 was give capabilities =p
```
- 如果euid从非0变为0，P(effective)将拷贝P(permitted)的值。

---
*To be continued*

## File capability extended attribute versioning
> To allow extensibility, the kernel supports a scheme to encode a
 version number inside the security.capability extended attribute that
 is used to implement file capabilities.  These version numbers are
 internal to the implementation, and not directly visible to user-
 space applications.  To date, the following versions are supported:

> VFS_CAP_REVISION_1
        This was the original file capability implementation, which
        supported 32-bit masks for file capabilities.

> VFS_CAP_REVISION_2 (since Linux 2.6.25)
        This version allows for file capability masks that are 64 bits
        in size, and was necessary as the number of supported
        capabilities grew beyond 32.  The kernel transparently
        continues to support the execution of files that have 32-bit
        version 1 capability masks, but when adding capabilities to
        files that did not previously have capabilities, or modifying
        the capabilities of existing files, it automatically uses the
        version 2 scheme (or possibly the version 3 scheme, as
        described below).

> VFS_CAP_REVISION_3 (since Linux 4.14)
        Version 3 file capabilities are provided to support namespaced
        file capabilities (described below).

        As with version 2 file capabilities, version 3 capability
        masks are 64 bits in size.  But in addition, the root user ID
        of namespace is encoded in the security.capability extended
        attribute.  (A namespace's root user ID is the value that user
        ID 0 inside that namespace maps to in the initial user
        namespace.)

        Version 3 file capabilities are designed to coexist with
        version 2 capabilities; that is, on a modern Linux system,
        there may be some files with version 2 capabilities while
        others have version 3 capabilities.

> Before Linux 4.14, the only kind of file capability extended
 attribute that could be attached to a file was a VFS_CAP_REVISION_2
 attribute.  Since Linux 4.14, the version of the security.capability
 extended attribute that is attached to a file depends on the
 circumstances in which the attribute was created.

> Starting with Linux 4.14, a security.capability extended attribute is
 automatically created as (or converted to) a version 3
 (VFS_CAP_REVISION_3) attribute if both of the following are true:

> (1) The thread writing the attribute resides in a noninitial user
     namespace.  (More precisely: the thread resides in a user
     namespace other than the one from which the underlying filesystem
     was mounted.)

> (2) The thread has the CAP_SETFCAP capability over the file inode,
     meaning that (a) the thread has the CAP_SETFCAP capability in its
     own user namespace; and (b) the UID and GID of the file inode
     have mappings in the writer's user namespace.

> When a VFS_CAP_REVISION_3 security.capability extended attribute is
 created, the root user ID of the creating thread's user namespace is
 saved in the extended attribute.

> By contrast, creating or modifying a security.capability extended
 attribute from a privileged (CAP_SETFCAP) thread that resides in the
 namespace where the underlying filesystem was mounted (this normally
 means the initial user namespace) automatically results in the
 creation of a version 2 (VFS_CAP_REVISION_2) attribute.

> Note that the creation of a version 3 security.capability extended
 attribute is automatic.  That is to say, when a user-space
 application writes (setxattr(2)) a security.capability attribute in
 the version 2 format, the kernel will automatically create a version
 3 attribute if the attribute is created in the circumstances
 described above.  Correspondingly, when a version 3
 security.capability attribute is retrieved (getxattr(2)) by a process
 that resides inside a user namespace that was created by the root
 user ID (or a descendant of that user namespace), the returned
 attribute is (automatically) simplified to appear as a version 2
 attribute (i.e., the returned value is the size of a version 2
 attribute and does not include the root user ID).  These automatic
 translations mean that no changes are required to user-space tools
 (e.g., setcap(1) and getcap(1)) in order for those tools to be used
 to create and retrieve version 3 security.capability attributes.

> Note that a file can have either a version 2 or a version 3
 security.capability extended attribute associated with it, but not
 both: creation or modification of the security.capability extended
 attribute will automatically modify the version according to the
 circumstances in which the extended attribute is created or modified.

## Namespaced file capabilities
 > Traditional (i.e., version 2) file capabilities associate only a set
 of capability masks with a binary executable file.  When a process
 executes a binary with such capabilities, it gains the associated
 capabilities (within its user namespace) as per the rules described
 above in "Transformation of capabilities during execve()".

 > Because version 2 file capabilities confer capabilities to the exe‐
 cuting process regardless of which user namespace it resides in, only
 privileged processes are permitted to associate capabilities with a
 file.  Here, "privileged" means a process that has the CAP_SETFCAP
 capability in the user namespace where the filesystem was mounted
 (normally the initial user namespace).  This limitation renders file
 capabilities useless for certain use cases.  For example, in user-
 namespaced containers, it can be desirable to be able to create a
 binary that confers capabilities only to processes executed inside
 that container, but not to processes that are executed outside the
 container.

 > Linux 4.14 added so-called namespaced file capabilities to support
 such use cases.  Namespaced file capabilities are recorded as version
 3 (i.e., VFS_CAP_REVISION_3) security.capability extended attributes.
 Such an attribute is automatically created in the circumstances
 described above under "File capability extended attribute version‐
 ing".  When a version 3 security.capability extended attribute is
 created, the kernel records not just the capability masks in the
 extended attribute, but also the namespace root user ID.




    





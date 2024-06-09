# Development Environment

## Tests

### Config and Comportement compared to NGINX

Use NGINX as a web server to test behaviour and compare with the program because there are both in HTTP 1.1.

You can use the following command to start an NGINX server in a Docker container:

```bash
docker run --rm -d -p 8080:80 --name nginx nginx
```

This command will start an NGINX server on port 8080. You can then access the server by visiting `http://localhost:8080` in your web browser.

### HTTP Request/Response

#### Tools

- 🥧 [HTTPie - WebApp to make HTTP request - Great UI](https://httpie.io/app)
- Browser
- Postman
- Curl

#### Curl

You can use the `curl` command to send an HTTP request to the NGINX server. For example, to send a `GET` request to the server, you can use the following command:

```bash
curl http://localhost:8080
```

##### Add headers

You can add headers to the request using the `-H` flag. For example, to send a `GET` request with a custom `User-Agent` header, you can use the following command:

```bash
curl -H "host: example.com" http://localhost:8080
```

## Allowed Functions

All in CPP98 standard library. (no boost)

### External functions allowed

<table>
  <thead>
    <tr>
      <th>Function</th>
      <th>Prototype</th>
      <th>Description</th>
      <th>Example</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>execve</td>
<td>

```cpp
int execve(
  const char *filename,
  char *const argv[],
  char *const envp[]);
```
</td>
      <td>Executes the program pointed to by filename.</td>
<td>

```cpp
char *args[] = {"/bin/ls", "-l", NULL};
execve(args[0], args, NULL);
```
</td>
    </tr>
    <tr>
      <td>dup</td>
<td>

```cpp
int dup(int oldfd);
```
</td>
      <td>Creates a copy of the file descriptor oldfd.</td>
<td>

```cpp
int newfd = dup(oldfd);
```
</td>
    </tr>
    <tr>
      <td>dup2</td>
<td>

```cpp
int dup2(
  int oldfd, 
  int newfd);
```
</td>
      <td>Makes newfd be the copy of oldfd, closing newfd first if necessary.</td>
<td>

```cpp
dup2(oldfd, newfd);
```
</td>
    </tr>
    <tr>
      <td>close</td>
<td>

```cpp
int close(int fd);
```

</td>
      <td>Closes the file descriptor fd.</td>
<td>

```cpp
close(fd);
```

</td>
    </tr>
    <tr>
      <td>fork</td>
<td>

```cpp
pid_t fork(void);
```

</td>
      <td>Creates a new process by duplicating the calling process.</td>
<td>

```cpp
pid_t pid = fork();
```

</td>
    </tr>
    <tr>
      <td>waitpid</td>
<td>

```cpp
pid_t waitpid(
  pid_t pid, 
  int *status, 
  int options);
```

</td>
      <td>Waits for a specific child process to terminate.</td>
<td>

```cpp
int status;
pid_t pid = waitpid(child_pid, &status, 0);
```

</td>
    </tr>
    <tr>
      <td>wait</td>
<td>

```cpp
pid_t wait(int *status);
```

</td>
      <td>Waits for any child process to terminate.</td>
<td>

```cpp
int status;
pid_t pid = wait(&status);
```

</td>
    </tr>
    <tr>
      <td>signal</td>
<td>

```cpp
void (
  *signal(
    int signum,
    void (*handler)(int))
  )(int);
```

</td>
      <td>Assigns a signal handler to a signal.</td>
<td>

```cpp
void handler(int signum) {
  // Handle signal
}

signal(SIGINT, handler);
```

</td>
    </tr>
    <tr>
      <td>kill</td>
<td>

```cpp
int kill(
  pid_t pid, 
  int sig);
```

</td>
      <td>Sends a signal to a process.</td>
<td>

```cpp
kill(pid, SIGKILL);
```

</td>
    </tr>
    <tr>
      <td>socket</td>
<td>

```cpp
int socket(
  int domain,
  int type,
  int protocol);
```

</td>
      <td>Creates an endpoint for communication.</td>
<td>

```cpp
int sockfd = socket(AF_INET, SOCK_STREAM, 0);
```

</td>
    </tr>
    <tr>
      <td>bind</td>
<td>

```cpp
int bind(
  int sockfd,
  const struct sockaddr *addr,
  socklen_t addrlen);
```

</td>
      <td>Assigns an address to a socket.</td>
<td>

```cpp
struct sockaddr_in addr;
addr.sin_family = AF_INET;
addr.sin_port = htons(8080);
addr.sin_addr.s_addr = INADDR_ANY;

bind(sockfd, (struct sockaddr *)&addr, sizeof(addr));
```

</td>
    </tr>
    <tr>
      <td>listen</td>
<td>

```cpp
int listen(
  int sockfd,
  int backlog);
```

</td>
      <td>Marks a socket as passive, allowing it to accept incoming connections.</td>
<td>

```cpp
listen(sockfd, 10);
```

</td>
    </tr>
    <tr>
      <td>accept</td>
<td>

```cpp
int accept(
  int sockfd,
  struct sockaddr *addr,
  socklen_t *addrlen);
```

</td>
      <td>Accepts a new incoming connection on a socket.</td>
<td>

```cpp
int newsockfd = accept(sockfd, NULL, NULL);
```

</td>
    </tr>
    <tr>
      <td>connect</td>
<td>

```cpp
int connect(
  int sockfd,
  const struct sockaddr *addr,
  socklen_t addrlen);
```

</td>
      <td>Initiates a connection on a socket.</td>
<td>

```cpp
struct sockaddr_in serv_addr;
serv_addr.sin_family = AF_INET;
serv_addr.sin_port = htons(8080); // Port number
inet_pton(AF_INET, "127.0.0.1", &(serv_addr.sin_addr)); // Server IP address
connect(sockfd, (struct sockaddr *)&serv_addr, sizeof(serv_addr));
```

</td>
    </tr>
    <tr>
      <td>send</td>
<td>

```cpp
ssize_t send(
  int sockfd,
  const void *buf,
  size_t len,
  int flags);
```

</td>
      <td>Sends data on a connected socket.</td>
<td>

```cpp
send(sockfd, "Hello, world!", 13, 0);
```

</td>
    </tr>
    <tr>
      <td>recv</td>
<td>

```cpp
ssize_t recv(
  int sockfd,
  void *buf,
  size_t len,
  int flags);
```

</td>
      <td>Receives data from a connected socket.</td>
<td>

```cpp
char buffer[1024];
recv(sockfd, buffer, 1024, 0);
```

</td>
    </tr>
    <tr>
      <td>select</td>
<td>

```cpp
int select(
  int nfds,
  fd_set *readfds,
  fd_set *writefds,
  fd_set *exceptfds,
  struct timeval *timeout);
```

</td>
      <td>Waits for one of a set of file descriptors to become ready to perform I/O.</td>
<td>

```cpp
fd_set readfds;
FD_ZERO(&readfds);
FD_SET(sockfd, &readfds);

select(sockfd + 1, &readfds, NULL, NULL, NULL);
```

</td>
    </tr>
    <tr>
      <td>poll</td>
<td>
  
  ```cpp
  int poll(
    struct pollfd *fds,
    nfds_t nfds,
    int timeout);
  ```

</td>
      <td>Waits for one of a set of file descriptors to become ready to perform I/O.</td>
<td>

```cpp
struct pollfd fds;
fds.fd = sockfd;
fds.events = POLLIN;

poll(&fds, 1, -1);
```

</td>
    </tr>
    <tr>
      <td>getaddrinfo</td>
<td>
  
```cpp
int getaddrinfo(
  const char *node,
  const char *service,
  const struct addrinfo *hints,
  struct addrinfo **res);
```

</td>
      <td>Resolves a host name and service name to a set of socket addresses.</td>
<td>
  
```cpp
struct addrinfo hints, *res;
hints.ai_family = AF_UNSPEC;
hints.ai_socktype = SOCK_STREAM;

getaddrinfo("www.example.com", "http", &hints, &res);
```

</td>
    </tr>
    <tr>
      <td>freeaddrinfo</td>
<td>

```cpp
void freeaddrinfo(struct addrinfo *res);
```

</td>
      <td>Frees the memory allocated for a linked list of addrinfo structures.</td>
<td>
  
```cpp
freeaddrinfo(res);
```

</td>
    </tr>
    <tr>
      <td>htons</td>
<td>
  
```cpp
uint16_t htons(uint16_t hostshort);
```

</td>
      <td>Converts a 16-bit hostshort from host byte order to network byte order.</td>
<td>
    
```cpp
uint16_t port = 8080;
uint16_t network_port = htons(port);
```

</td>
    </tr>
    <tr>
      <td>htonl</td>
<td>

```cpp
uint32_t htonl(uint32_t hostlong);
```

</td>
      <td>Converts a 32-bit hostlong from host byte order to network byte order.</td>
<td>

```cpp
uint32_t address = 0x7F000001; //
uint32_t network_address = htonl(address);
```

</td>
    </tr>
    <tr>
      <td>epoll_create</td>
<td>
  
```cpp
int epoll_create(int size);
```

</td>
      <td>Creates an epoll instance.</td>
<td>

```cpp
int epfd = epoll_create(1);
```

</td>
    </tr>
    <tr>
      <td>epoll_ctl</td>
<td>

```cpp
int epoll_ctl(
  int epfd,
  int op,
  int fd,
  struct epoll_event *event);
```

</td>
      <td>Controls an epoll instance.</td>
<td>

```cpp
struct epoll_event event;

event.events = EPOLLIN;
event.data.fd = sockfd;

epoll_ctl(epfd, EPOLL_CTL_ADD, sockfd, &event);
```

</td>
    </tr>
    <tr>
      <td>epoll_wait</td>
<td>

```cpp
int epoll_wait(
  int epfd,
  struct epoll_event *events,
  int maxevents,
  int timeout);
```

</td>
      <td>Waits for events on an epoll instance.</td>
<td>

```cpp
struct epoll_event events[10];
int n = epoll_wait(epfd, events, 10, -1);
```

</td>
    </tr>
  </tbody>
</table>

... and more.

### Poll and Select

The `poll()` and `select()` functions are used to monitor multiple file descriptors, waiting until one or more of the file descriptors become ready for I/O operations. Here's a brief explanation of each function:

- **poll()**: The `poll()` function waits for one of a set of file descriptors to become ready to perform I/O. It is similar to `select()`, but it provides more flexibility and is more efficient for large numbers of file descriptors. The `poll()` function is available on most Unix-like operating systems.

- **select()**: The `select()` function waits for one of a set of file descriptors to become ready to perform I/O. It is commonly used in network programming to monitor multiple sockets for read/write events. The `select()` function is available on most Unix-like operating systems.

Both functions allow you to specify a timeout value, so you can wait for a certain amount of time before returning if no file descriptors become ready. They also allow you to specify sets of file descriptors to monitor for read, write, and error events.

#### Epoll

The `epoll` API is a more scalable and efficient mechanism for monitoring multiple file descriptors in Unix-like operating systems. It provides better performance than `poll()` and `select()` for large numbers of file descriptors. Here's a brief explanation of the `epoll` API:

- **epoll_create()**: The `epoll_create()` function creates an epoll instance, which is used to monitor file descriptors for I/O events.

- **epoll_ctl()**: The `epoll_ctl()` function controls an epoll instance, allowing you to add, modify, or remove file descriptors from the set of monitored descriptors.

- **epoll_wait()**: The `epoll_wait()` function waits for events on an epoll instance, returning information about the file descriptors that are ready for I/O operations.

## Allowed Macros

The **FD_SET**, **FD_CLR**, **FD_ISSET**, and **FD_ZERO** macros are essential tools for working with the `select()` function in Unix-like operating systems. They operate on `fd_set structures`, which are used to track the readiness of file descriptors for various **I/O operations**. Here's a brief explanation of each macro:

<table>
  <thead>
    <tr>
      <th>Macro</th>
      <th>Prototype</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>FD_SET</td>
<td>

```cpp
void FD_SET(int fd, fd_set *set);
```
</td>
<td>

**Adds the file descriptor fd to the set set**. It marks the file descriptor as ready for the operation specified in the `select()` call (e.g., reading, writing). This is useful for initializing the set of file descriptors you're interested in monitoring.

</td>
    </tr>
    <tr>
      <td><strong>FD_CLR</td>
<td>

```cpp
void FD_CLR(int fd, fd_set *set);
```

</td>
<td>

**Removes the file descriptor fd from the set set**. It clears the mark indicating readiness for the specified operation. This is useful when you want to stop monitoring a particular file descriptor.

</td>
    </tr>
    <tr>
      <td><strong>FD_ISSET</td>
<td>

```cpp
int FD_ISSET(int fd, fd_set *set);
```

</td>
<td>

**Checks if a given file descriptor is part of a file descriptor set**. It returns a non-zero value if the file descriptor is marked as ready for the specified operation, and 0 otherwise. This is used after calling select() to determine which file descriptors are now ready for the requested operation.

</td>
    </tr>
    <tr>
      <td><strong>FD_ZERO</td>
<td>

```cpp
void FD_ZERO(fd_set *set);
```

</td>
<td>

**Initializes a file descriptor set to have zero bits for all file descriptors**. It effectively clears all previously added file descriptors from the set. This is usually called before adding specific file descriptors to the set using `FD_SET`.

</td>
    </tr>
  </tbody>
</table>

These macros are part of the mechanism that allows `select()` to monitor multiple file descriptors simultaneously, waiting for them to become ready for reading, writing, or having an error condition. By manipulating these sets, you can dynamically control which file descriptors `select()` should consider.

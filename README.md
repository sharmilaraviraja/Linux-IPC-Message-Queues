# Linux-IPC-Message-Queues
Linux IPC-Message Queues

# AIM:
To write a C program that receives a message from message queue and display them

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux message queues API 

### Step 3:

Execute the C Program for the desired output. 

# PROGRAM:

## C program that receives a message from message queue and display them


#include <stdio.h>
#include <stdlib.h>
#include <sys/ipc.h>
#include <sys/msg.h>

struct message {
    long msg_type;
    char msg_text[100];
};

int main() {
    int msgid;
    struct message msg;

    msgid = msgget(1234, 0666 | IPC_CREAT);

    msgrcv(msgid, &msg, sizeof(msg.msg_text), 1, 0);

    printf("Received message: %s\n", msg.msg_text);

    msgctl(msgid, IPC_RMID, NULL);

    return 0;
}


## OUTPUT

<img width="422" height="207" alt="image" src="https://github.com/user-attachments/assets/f859f851-f86e-4381-8bf9-2d4a09c8c3b0" />
# RESULT:
The programs are executed successfully.

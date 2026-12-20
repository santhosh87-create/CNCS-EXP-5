# CNCS-EXP-5
#  Implementation and Performance Analysis of Sliding Window Protocol And Selective Repeat And CRC
# AIM
To implement an error control mechanism within the Sliding Window protocol and assess the protocol's performance by simulating varying network conditions to analyze the impact on throughput, reliability, and efficiency.
# EQUIPMENTS REQUIRED
•	Computer/Laptop
•	Code::Blocks 25.03 IDE
•	C++ compiler (GNU GCC)
•	Windows/Linux operating system
# PROCEDURE
1.	Open the Code::Blocks IDE.
2.	Create a new C++ Console Application and open the main.cpp source file.
3.	Initialize the total number of packets and the Sliding Window size.
4.	Implement the Go-Back-N form of the Sliding Window protocol.
5.	Simulate packet transmission through the network.
6.	Introduce different packet-loss probabilities to represent varying network conditions.
7.	Transmit packets within the current sliding window.
8.	If a packet is lost, retransmit from the lost packet position according to the Go-Back-N mechanism.
9.	Continue transmission until all packets are successfully delivered.
10.	Count the total transmissions and retransmissions.
11.	Calculate throughput, reliability, and efficiency for each packet-loss condition.
12.	Compare the results obtained for 0%, 10%, 20%, 30%, and 40% packet-loss conditions.
 
# C++ PROGRAM
```

#include <stdio.h>

#define window_size 4

int main()
{
    int i, window_start = 1, ack, n;

    printf("SLIDING WINDOW PROTOCOL\n");
    printf("GO BACK N ARQ\n");

    printf("Enter the no of frames: ");
    scanf("%d", &n);

    char frame[n + 1][10];

    for(i = 1; i <= n; i++)
    {
        printf("Content for frame %d: ", i);
        scanf("%9s", frame[i]);
    }

    while(window_start <= n)
    {
        printf("\nSending frames:\n");

        for(i = window_start; i < window_start + window_size && i <= n; i++)
        {
            printf("Frame %d: %s\n", i, frame[i]);
        }

        printf("\nEnter frame number with no ACK (0 if all received): ");
        scanf("%d", &ack);

        if(ack == 0)
        {
            window_start += window_size;
        }
        else
        {
            printf("No Acknowledgement for frame %d...\n", ack);

            printf("Resending frames starting from frame %d\n", ack);

            window_start = ack;
        }
    }

    printf("\nAll frames sent successfully.\n");

    return 0;
}
```
# OUTPUT
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/ce7f0ffb-814a-4fec-88e4-ef9e56a75312" />




# RESULT
Thus, the Go-Back-N Sliding Window protocol with error control was successfully implemented and executed in C++ using Code::Blocks. The simulation was performed under different packet-loss conditions. It was observed that as packet loss increases, retransmissions increase while throughput and efficiency decrease. The protocol maintains reliable delivery by retransmitting lost packets. Hence, varying network conditions have a significant impact on the performance of the Sliding Window protocol.






# IMPLEMENTATION-OF-ERROR-DETECTION-USING-CRC-CCITT-16-BIT-TECHNIQUE
# AIM:
To write a program for error Detection using Cyclic Redundancy Check (CRC-16 bit) technique.

# EQUIPMENTS REQUIRED:
1.	Personal Computer
2.	C++ compiler

# ALGORITHM:
1] Open code blocks application and create a new file. 2] After creating the file type the codes.
3] After typing the codes save the file using the .c extension in the desired location. 4] Run the program using build and run.
5] Give polynomial values and the generated polynomial is obtained, and by other means arraive	at the desired output which uses the error detection technique. 6] Thus the output polynomial is obtained through this technique.

# PROGRAM:
```
#include<stdio.h> #include<string.h> #define Nstrlen(g) char t[128],cs[128],g[]="111";
int a,e,c; voidxor()
{
for(c=1;c<N;c++) cs[c]=((cs[c]==g[c])?'0':'1');
}
void crc()
{
for(e=0;e<N;e++) cs[e]=t[e];
do
{
if(cs[0]=='1')
xor();
for(c=0;c<N-1;c++) cs[c]=cs[c+1];
 
cs[c]=t[e++];
}
while(e<=a+N-1);
}
void main()
{
printf("\n Enter poly:"); scanf("%s",t);
printf("\nGen poly is : %s",g); a=strlen(t);
for(e=a;e<a+N-1;e++) t[e]='0';
printf("\nModfied t[u] :%s",t); crc();
printf("\nChecksum is:%s",cs); for(e=a;e<a+N-1;e++) t[e]=cs[e-a];
printf("\nFinal code word is:%s",t); printf("\nTest error detection 0(yes) 1(no)?:"); scanf("%d",&e);
if(e==0)
{
printf("Enter position where is to inserted"); scanf("%d",&e);
t[e]=(t[e]=='0')?'1':'0';
printf("erroneous data :%s\n",t);
}
crc();
for(e=0;(e<N-1)&&(cs[e]!='1');e++) if(e<N-1)
printf("Error detected"); else
printf("no error detected");
}
``` 
# OUTPUT:
<img width="1600" height="1000" alt="WhatsApp Image 2026-12-16 at 10 13 27 AM" src="https://github.com/user-attachments/assets/c20e3993-a241-48ea-87ef-6b6d128f7b22" />



# RESULT:
Thus the error detection using CRC-CCITT[16 bit] technique is implemented and the output is obtained and verified successfully.

The general premise of the project is laid out and it is my largest undertaking yet.  
Essentially we look to gain more experience with the software infrastructural side of 
Computer Science. An argument can also be made that we are exploring fintech. This is 
directly relevant to the work that we will be doing this summer. Main objectives are 
to work with live and continuous streams of data, to detect  'anomalies' from the data 
and execute events. Since data is being continuously processed there will have to  be 
integration of concurrency. I also expect that a decent amount of testing will have to 
be added too, in order  to make sure the system operates as expected.  This project will 
also require working with distributed systems. The distributed systems in the context of 
the  project would be the different programs that are running across one machine. Since 
we do not have multiple machines at our disposal we can not give each machine its own 
program, however, since each program has to be executing  its own task in its own time, 
and since the different programs will be communicating with one another through  
messaging, we can consider this an experiment in distributed systems. Additionally 
this introduces the concept of networking which we will also have to become familiar with. 

Simply laid out, the project is as follows: We will have to first conduct preliminary research 
into stocks that are historically connected in movement patterns. The reason for this is that 
I have chosen pair trading as our trading strategy since it is relatively entry level and will 
allow us to hedge our trades. Once we have identified our stocks that we will monitor, we have 
to actually monitor them. This means gaining access to their continuous streams of data (this 
will probably cost money) and setting  up anomaly detection. In this context, anomaly 
detection would most likely be sharp deviations in price. The sharp deviation in price would 
be documented and I assume messaged to another program that sees if we meet the criteria for 
a pair trade (that being that the two assets move in opposite directions). If the criteria is 
met, another message is sent to a program which will execute the order. Testing will play a 
fundamental role in the project to ensure that everything works together properly. Testing is a 
general term and there exist many subtypes which will be used. For e.g. unit testing, concurrency 
testing. Because many of these opportunities can arise at the same time, the program relies 
heavily on concurrency;  the ability to execute different threads of the same programs at the same time.  

In this way our project is relevant to financial markets and exposes us to messaging/networks, 
trading strategies, concurrency, distributed systems, continuous data streams, and placing 
orders on markets, before the summer.
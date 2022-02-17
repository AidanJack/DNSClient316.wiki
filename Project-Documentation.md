## Project Files:

### dnsClient.py: <br>
dnsClient.py is the main program file. To send a DNS request, run this program file in the following format:

"python dnsClient.py [-t | --timeout value] [-r | --retries value] [-p | --port value] [-mx | -ns] @a.b.c.d domain"

Timeout: <br>
An integer representing the max time in seconds for which the socket is allowed to wait for a response before resending the query packet.

Retries: <br>
An integer representing the max number of times the socket can send the query packet.

Port: <br>
An integer representing the port on which the socket will establish a connection to the server.

Mail Server: <br>
-mx flag sets the type of DNS query to mail server.

Name Server: <br>
-ns flag sets the type of DNS query to name server.

IP Address: <br>
IP address of the DNS server in the form of @a.b.c.d where a, b, c, and d are integer bytes.

Domain: <br>
Domain name to query for.

### argumentparser.py: <br>
argumentparser.py is a custom command line argument parser. To use, create a parser object and pass it the system arguments. This parses the arguments into object attributes.

### dns.py: <br>
dns.py is a static class containing packet processing methods to support type-A, Name Server, and Mail Server DNS packets. 

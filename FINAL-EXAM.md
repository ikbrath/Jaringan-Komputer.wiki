Nama: Ikbar Athallah Taufik  
 NRP: 1224800003

Question  below are based on the trace file tcp-ethereal-trace-1 in   
http://gaia.cs.umass.edu/wireshark-labs/wireshark-traces.zip

Answer the following questions for the TCP segments:
1. What is the IP address and TCP port number used by your client computer (source) to transfer the file to gaia.cs.umass.edu? (10%)
   Answer: 
   
![image](https://github.com/user-attachments/assets/c1759df6-30c6-437b-9d4d-3638337fffb0)

- IP address Src: 192.168.1.102
- TCP port number Src : 1161

2. What does gaia.cs.umass.edu use the IP address and port number to receive the file. (Attach the screenshot of your Wireshark's display) (10%)
   Answer: 

![image](https://github.com/user-attachments/assets/8708f458-f743-442c-a4fd-115754abd596)

- IP address Dst: 128.119.245.12
- Port number Dst : 80

3. What is the sequence number of the TCP SYN segment that is used to initiate the TCP connection between the client computer and gaia.cs.umass.edu? What is it in the segment that identifies the segment as a SYN segment? (Attach the screenshot of your Wireshark's display) (10%)

<a> Answer: 

![image](https://github.com/user-attachments/assets/8dffc449-0ec4-47c9-a0cf-2d6c59a5b6d0)
![image](https://github.com/user-attachments/assets/d076723e-faf1-4751-8cf6-7bc87c36623e)

- Sequence number of the TCP SYN segment is used to initiate the TCP connection between the client computer and gaia.cs.umass.edu. The value is 0 in this trace. 
- Sequence Number: A sequence number of 0 on a SYN packet indicates that this is the beginning of a sequence of bytes to be sent.
- Flag SYN=1: This indicates that this packet is a request to initiate a connection.
- ACK flag = 1 (on some packets): Occasionally, the ACK flag can also be 1 on SYN packets. This can happen for several technical reasons or different implementations.
-  Flag (SYN-ACK = 1): This flag is usually raised in response to a SYN, indicating that the receiver is ready to establish a connection.


4. What is the sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN? What is the value of the ACKnowledgement field in the SYNACK segment? How did gaia.cs.umass.edu determine that value? What is it in the segment that identifies the segment as a SYNACK segment? (Attach the screenshot of your Wireshark's display) (10%)

![image](https://github.com/user-attachments/assets/96885537-8e10-4260-adc4-e0dd4a98393f)

5. What is the sequence number of the TCP segment containing the HTTP POST command? Note that in order to find the POST command, you’ll need to dig into the packet content field at the bottom of the Wireshark window, looking for a segment with a “POST” within its DATA field.(Attach the screenshot of your Wireshark's display) (15%)

![image](https://github.com/user-attachments/assets/b8b8536f-ee76-4754-bdce-e660c8c7b522)

6. Consider the TCP segment containing the HTTP POST as the first segment in the TCP connection. What are the sequence numbers of the first six TCP connection segments (including the HTTP POST segment)? At what time was each segment sent? When was the ACK for each segment received? Given the difference between when each TCP segment was sent, and when its acknowledgement was received, what is the RTT value for each of the six segments? What is the EstimatedRTT value (see page 237 in textbook) after the receipt of each ACK? Assume that the value of the EstimatedRTT is equal to the measured RTT for the first segment, and then is computed using the EstimatedRTT equation on page 237 for all subsequent segments. (30%)

- Note: Wireshark has a nice feature that allows you to plot the RTT for each of the TCP segments sent. Select a TCP segment in the “listing of captured packets” window that is being sent from the client to the gaia.cs.umass.edu server. Then select: Statistics->TCP Stream Graph->Round Trip Time Graph.

The HTTP POST segment is considered as the first segment. Segments 1 – 6 are No. 4, 5, 7, 8, 10, and 11 in this trace respectively. 
The ACKs of segments 1 – 6 are No. 6, 9, 12, 14, 15, and 16 in this trace. 

- Segment 1 sequence number: 1 
- Segment 2 sequence number: 566 
- Segment 3 sequence number: 2026 
- Segment 4 sequence number: 3486
- Segment 5 sequence number: 4946 
- Segment 6 sequence number: 6406


The sending time and the received time of ACKs are tabulated in the following table.

Segment | Sent   Time | ACK   received time | RTT   (seconds)
-- | -- | -- | --
Segment   1 | 0.026477 | 0.053937 | 0.02746
Segment   2 | 0.041737 | 0.077294 | 0.035557
Segment   3 | 0.054026 | 0.124085 | 0.070059
Segment   4 | 0.054690 | 0.169118 | 0.11443
Segment   5 | 0.077405 | 0.217299 | 0.13989
Segment   6 | 0.078157 | 0.267802 | 0.18964

EstimatedRTT = 0.875 * EstimatedRTT + 0.125 * SampleRTT 

EstimatedRTT after the receipt of the ACK of segment 1: 
EstimatedRTT = RTT for Segment 1 = 0.02746 second 

EstimatedRTT after the receipt of the ACK of segment 2: 
EstimatedRTT = 0.875 * 0.02746 + 0.125 * 0.035557 = 0.0285 

EstimatedRTT after the receipt of the ACK of segment 3: 
EstimatedRTT = 0.875 * 0.0285 + 0.125 * 0.070059 = 0.0337

 EstimatedRTT after the receipt of the ACK of segment 4:
 EstimatedRTT = 0.875 * 0.0337+ 0.125 * 0.11443 = 0.0438 

EstimatedRTT after the receipt of the ACK of segment 5:
 EstimatedRTT = 0.875 * 0.0438 + 0.125 * 0.13989 = 0.0558 

EstimatedRTT after the receipt of the ACK of segment 6: 
EstimatedRTT = 0.875 * 0.0558 + 0.125 * 0.18964 = 0.0725 second
![image](https://github.com/user-attachments/assets/2e15af66-1342-4cea-8db6-db811fbd8bdc)
![image](https://github.com/user-attachments/assets/41992f90-4997-4c64-a5f8-4058580c5903)
![image](https://github.com/user-attachments/assets/2b8caf1f-fa9d-40f3-9d1a-3174661eaf8a)


7. What is the length of each of the first six TCP segments?(Attach the screenshot of your Wireshark's display)  (15%)
![image](https://github.com/user-attachments/assets/00f317e3-c3ff-476d-8dc4-dcd9808a03db)
![image](https://github.com/user-attachments/assets/b50d10dd-5176-47c3-b952-57f05763d4be)
![image](https://github.com/user-attachments/assets/12faed2f-3f5e-4046-8a3b-d5fe153a4ffa)




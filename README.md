<h2>TCP Stream Analysis of GitHub HTTPS Traffic</h2>

<h2>Objective</h2>
Capture live HTTPS traffic generated while accessing GitHub and analyze the TCP stream using Wireshark.

<h2>Tools used</h2>
Wireshark

Web browser

Github page

<h2>project steps..</h2>

<h2>I opened wireshark, selected an active network interface and began the capture..<h2>

<img width="933" height="503" alt="image" src="https://github.com/user-attachments/assets/baab0081-4cd9-49cd-b3c3-209bb84f0703" />

<h2>Next, i generated a github traffic by visiting github.com and applied a filter to view the traffic</h2>

<img width="956" height="509" alt="image" src="https://github.com/user-attachments/assets/2704eda5-045e-4af8-9a3e-d00a91c3bbbc" />

<h2>I identified the github traffic by opening the TLS packet and verifying server name indication (SNI)</h2>


<img width="938" height="491" alt="image" src="https://github.com/user-attachments/assets/42befb69-244f-45a9-89d3-5aeecf3eb4a2" />

<h2>I followed the TCP stream next</h2>


<img width="953" height="515" alt="image" src="https://github.com/user-attachments/assets/7eb93c7b-331d-481c-9d4e-4c62c069602e" />


<img width="939" height="518" alt="image" src="https://github.com/user-attachments/assets/675b3351-78d8-4a05-a2ee-f826ae9a0f59" />


<h2>I analyzed the TCP handshake by applying the filter. The first three packets in the info column is the three way handshake and it confirms the TCP connection was successfully established  with github..</h2>

<img width="946" height="517" alt="image" src="https://github.com/user-attachments/assets/9340ae35-2b35-4d22-b084-c36813c804b2" />


<h2>i viewed the statistics to observe clientand server communication pattern (conversations and endpoint)</h2>


<h2>The endpoint communication.</h2>

<img width="947" height="493" alt="image" src="https://github.com/user-attachments/assets/da530d39-d496-44a5-9dc7-433faa316075" />

<h2>The conversations..</h2>

<img width="947" height="504" alt="image" src="https://github.com/user-attachments/assets/42b3b4cd-d38a-4f37-bd2c-df66583aaadd" />

<h2>Finally, i saved the captured file for future analysis..</h2>

<img width="945" height="511" alt="image" src="https://github.com/user-attachments/assets/c1e5c10b-4f4f-42e7-bdc8-986915f0b062" />

<img width="938" height="512" alt="image" src="https://github.com/user-attachments/assets/6b5b2c74-5664-40c3-b16c-7ad36ee46a45" />


<h2>Lessons learned..</h2>

GitHub traffic uses HTTPS over TCP port 443

TLS encryption protects the payload, ensuring secure communication

TCP provides reliable, ordered delivery via the three-way handshake

Following TCP streams in Wireshark allows visualization of client-server interaction

Statistics help identify active endpoints, conversations, and traffic patterns

Saving .pcap files allows documentation and future analysis

<h2>In conlusion</h2>

This project demonstrates hands-on analysis of encrypted GitHub traffic using Wireshark. By filtering HTTPS packets, inspecting the TLS handshake, and following the TCP stream, I learned how TCP connections are established, how encrypted traffic flows, and how to use Wireshark’s statistics to analyze network communication. Saving the capture also allows for documentation and future analysis..


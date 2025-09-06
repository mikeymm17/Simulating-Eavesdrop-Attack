<h1>Simulating an Eavesropping Attack</h1>



<h2>Description</h2>
Project simulating an eavesdropping attack using Wireshark to capture and analyze unencrypted network traffic. The process involved starting a packet capture on Ethernet0, generating traffic by accessing a website through Google Chrome, and then filtering the captured data for HTTP packets. The captured traffic was reviewed to demonstrate how sensitive information can be exposed when transmitted in plaintext. Finally, the capture file was saved for analysis. This lab provided hands-on experience with using Wireshark for packet sniffing and highlighted the risks of unsecured communication protocols..
<br />


<h2>🔧 Languages & Technologies Utilized</h2>

Wireshark – an open-source packet analyzer used to capture and analyze network traffic.

Ethernet0 interface – the network interface used to capture packets.

Google Chrome – generates network traffic by visiting a website .

Operating System environment (Windows or Linux VM) – where Wireshark and Chrome are running.

<h2>🌐Environments Used </h2>

- <b>💻🖥️ → 🐾 Wireshark → 🌐 Browser Traffic (HTTP) → 👀 Packet Analysis</b> (21H2)

<h2>🚶Program walk-through:</h2>

<p align="center">
Launched Wireshark from the desktop, selected the Ethernet0 interface, and started capturing network packets: <br/>
<img src="https://i.imgur.com/1YJpmHW.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Selected the Ethernet0 interface in Wireshark and started packet capture. Then minimized Wireshark, generated network traffic using a browser, and returned to Wireshark to stop capturing packets.:  <br/>
<img src="https://i.imgur.com/nGBKxvd.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Applied an http filter to the captured packets, reviewed the packet details, and saved the capture file in the Documents folder..: <br/>
<img src="https://i.imgur.com/RtB0lRy.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />


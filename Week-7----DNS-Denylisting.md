**Mitre D3fend Artifact**: Network Isolation - [DNS Denylisting](https://d3fend.mitre.org/technique/d3f:DNSDenylisting/)

OS: Linux

Application: DNS RPZ (bind)

Testing: Established rules on the domain controller to block multiple domains based on their domain names using DNS RPZ and attempted to reach those domains on the client. The DNS RPZ Rules successfully blocked the denylisted domains.

DNS RPZ Rules on the domain controller with denylisted domains.
![image](https://user-images.githubusercontent.com/54853006/180910467-1ef68007-6d2c-4a91-9611-a5123dce930e.png)

Amazon.com being blocked on the client due to being a denylisted domain in DNS RPZ.
![image](https://user-images.githubusercontent.com/54853006/180909682-b7a875f0-c473-47d6-87d4-47b5845b7f8f.png)


Conclusion: DNS RPZ successfully performs DNS Denylisting.
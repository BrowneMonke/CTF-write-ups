# Ph4nt0m 1ntrud3r

## Description
A digital ghost has breached my defenses, and my sensitive data has been stolen! 😱💻 Your mission is to uncover how this phantom intruder infiltrated my system and retrieve the hidden flag.\
To solve this challenge, you'll need to analyze the provided PCAP file and track down the attack method. The attacker has cleverly concealed his moves in well timely manner. Dive into the network traffic, apply the right filters and show off your forensic prowess and unmask the digital intruder!\
Find the PCAP file here Network Traffic PCAP file and try to get the flag:
```
https://challenge-files.picoctf.net/c_verbal_sleep/586d0206891cc683bae1160ad6b0e05d7e10e7b2df122c0441ab06581038dd32/myNetworkTraffic.pcap
```

## Solution
The sequence of packets didn't coincide with the timestamps of the packets. This was seen as a clue since the description mentioned the atacker's moves were concealed in a "timely manner".\
Therefore, I sorted the packets by time. The payload in each packet contained a seemingly base64 encoded string. The packets with ```LEN=12``` decoded correctly while those with ```LEN=8``` didn't.

The solution:\
Filtering on ```tcp.len==12``` and sorting on ```ascending Time```, the base64 strings in each payload gave parts of the flag. However the final part of the flag was still missing, which was found in the ONLY packet with ```LEN=4```. Pasting these strings sequentially in CyberChef revealed the flag:
```
cGljb0NURg==
ezF0X3c0cw==
bnRfdGg0dA==
XzM0c3lfdA==
YmhfNHJfMg==
ZTFmZjA2Mw==
fQ==
```
```
picoCTF{1t_w4snt_th4t_34sy_tbh_4r_2e1ff063}
```
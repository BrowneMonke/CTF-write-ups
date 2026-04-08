# RED

## Description

RED, RED, RED, RED

Download the image: [red.png](https://challenge-files.picoctf.net/c_verbal_sleep/831307718b34193b288dde31e557484876fb84978b5818e2627e453a54aa9ba6/red.png)

## Solution
Downloaded the image using:
```
wget https://challenge-files.picoctf.net/c_verbal_sleep/831307718b34193b288dde31e557484876fb84978b5818e2627e453a54aa9ba6/red.png
```

After downloading, I decided to do a general read of the binary file with:
```
cat red.png
```
This resulted in the following output:
 ```
 PNG

IHD>atEXtPoem
**C**rimson heart, vibrant and bold,
**H**earts flutter at your sight.
**E**venings glow softly red,
**C**herries burst with sweet life.
**K**isses linger with your warmth.
**L**ove deep as merlot.
**S**carlet leaves falling softly,
**B**old in every stroke.xIDATxKr1Q)?3"AP0Mվ4ݒ6ɚݟ5ɒ$M4i'zOK-k֤;×;9M$]=Mvγri՞=y{_zN{Yٙ_sy!}g;-Rx~nyo8;P$gpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgpgp߱v&֑IENDB`
```

Noticing the "CHECK LSB" and the IDAT chunk, I decided to use ```zsteg red.png``` for further analysis. The output of zsteg:
```
meta Poem           .. text: "Crimson heart, vibrant and bold,\nHearts flutter at your sight.\nEvenings glow softly red,\nCherries burst with sweet life.\nKisses linger with your warmth.\nLove deep as merlot.\nScarlet leaves falling softly,\nBold in every stroke."
b1,rgba,lsb,xy      .. text: "cGljb0NURntyM2RfMXNfdGgzX3VsdDFtNHQzX2N1cjNfZjByXzU0ZG4zNTVffQ==cGljb0NURntyM2RfMXNfdGgzX3VsdDFtNHQzX2N1cjNfZjByXzU0ZG4zNTVffQ==cGljb0NURntyM2RfMXNfdGgzX3VsdDFtNHQzX2N1cjNfZjByXzU0ZG4zNTVffQ==cGljb0NURntyM2RfMXNfdGgzX3VsdDFtNHQzX2N1cjNfZjByXzU0ZG4zNTVffQ=="
b1,rgba,msb,xy      .. file: OpenPGP Public Key
b2,g,lsb,xy         .. text: "ET@UETPETUUT@TUUTD@PDUDDDPE"
b2,rgb,lsb,xy       .. file: OpenPGP Secret Key
b2,bgr,msb,xy       .. file: OpenPGP Public Key
b2,rgba,lsb,xy      .. file: OpenPGP Secret Key
b2,rgba,msb,xy      .. text: "CIkiiiII"
b2,abgr,lsb,xy      .. file: OpenPGP Secret Key
b2,abgr,msb,xy      .. text: "iiiaakikk"
b3,rgba,msb,xy      .. text: "#wb#wp#7p"
b3,abgr,msb,xy      .. text: "7r'wb#7p"
b4,b,lsb,xy         .. file: 0421 Alliant compact executable not stripped
```
The second line revealed a base64 encoded text, which translated to the flag:
```
picoCTF{r3d_1s_th3_ult1m4t3_cur3_f0r_54dn355_}
```
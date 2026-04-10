# Even RSA CAN BE BROKEN???

## Description
 This service provides you an encrypted flag. Can you decrypt it with just N & e?

## Solution

### Given data
```
akshat@vbox-akshat:~/even_rsa_can_be_broken$ nc verbal-sleep.picoctf.net 59055
N: 17424218657402090610582318451502172738337444430772972136292745544767906584318488401002625346646351645189277378699003810464126268012783788505396974994982786
e: 65537
cyphertext: 15685574835822680054155940272243002361365440278498160893128500944614633786405672028595251013294643557099798973232871238791832719541071610547040823613990233
```
### Given encryption code
encrypt.py
```
<code>
```

### Decryption script
```
# Given data
N = 17424218657402090610582318451502172738337444430772972136292745544767906584318488401002625346646351645189277378699003810464126268012783788505396974994982786
e = 65537
ct = 15685574835822680054155940272243002361365440278498160893128500944614633786405672028595251013294643557099798973232871238791832719541071610547040823613990233

def solve():
    print("[*] Exploiting even Modulus (N)...")

    # N = p*q (from encrypt.py)
    # N is even => p must be 2
    p = 2
    q = N // p
    
    print(f"[+] Found p: {p}")
    print(f"[+] Found q: {q}")

    # Reconstruct private key
    # Euler's totient function: phi(N) = (p-1) * (q-1)
    phi = (p-1) * (q-1)

    # In RSA cryptography in general, <d> is the private key ( specifically known as the <private decryption exponent> )
    d = pow(e, -1, phi)
    

    # Decrypt the ciphertext
    print("[*] Decrypting...")
    m = pow(ct, d, N)

    # Convert the resulting integer back to text without pycryptodome
    flag_bytes = m.to_bytes((m.bit_length() + 7) // 8, byteorder='big')

    print("\n[+] FLAG:")
    print(flag_bytes.decode(errors='ignore'))

if __name__ == "__main__":
    solve()
```

Upon running the decryption scrip, the flag is revealed:
```
akshat@vbox-akshat:/media/sf_write-ups/PicoCTF-2025/cryptography/even_rsa_can_be_broken$ python3 solution.py 
[*] Exploiting even Modulus (N)...
[+] Found p: 2
[+] Found q: 8712109328701045305291159225751086369168722215386486068146372772383953292159244200501312673323175822594638689349501905232063134006391894252698487497491393
[*] Decrypting...

[+] FLAG:
picoCTF{tw0_1$_pr!m3de643ad5}
```

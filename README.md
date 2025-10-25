# ElGamal-Cryptosystem
The ElGamal Cryptosystem is a public-key cryptosystem based on the difficulty of the Discrete Logarithm Problem (DLP). It is often used for digital signatures but can also be used for encryption.Core AlgorithmThe system relies on a large prime $p$ and a generator $g$ for a multiplicative group $\mathbb{Z}_p^*$.

```py
import random

def modinv(a, p):
    return pow(a, -1, p)

def keygen(p, g):
    x = random.randint(2, p - 2)
    y = pow(g, x, p)
    return x, y

def encrypt(p, g, y, m):
    k = random.randint(2, p - 2)
    c1 = pow(g, k, p)
    c2 = (m * pow(y, k, p)) % p
    return c1, c2

def decrypt(p, x, c1, c2):
    s = pow(c1, x, p)
    m = (c2 * modinv(s, p)) % p
    return m


# Example
p = 467  # prime modulus
g = 2    # generator

# Key generation
x, y = keygen(p, g)
print("Private Key:", x)
print("Public Key:", y)

# Encryption
message = 123
c1, c2 = encrypt(p, g, y, message)
print("\nCiphertext: (", c1, ",", c2, ")")

# Decryption
decrypted = decrypt(p, x, c1, c2)
print("Decrypted Message:", decrypted)

```
## OUTPUT:
<img width="807" height="313" alt="image" src="https://github.com/user-attachments/assets/2a59e294-4236-41e4-b77a-1361006a1f58" />

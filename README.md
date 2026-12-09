# EX-NO-9-RSA-Algorithm

## AIM:
To Implement RSA Encryption Algorithm in Cryptography

## Algorithm:


Step 1: Design of RSA Algorithm  
The RSA algorithm is based on the mathematical difficulty of factoring the product of two large prime numbers. It involves generating a public and private key pair, where the public key is used for encryption, and the private key is used for decryption.

Step 2: Implementation in Python or C 
This algorithm can be implemented in languages like Python or C by performing large integer calculations for key generation, encryption, and decryption, utilizing libraries for modular arithmetic if necessary.

Step 3: Algorithm Description  
1. Key Generation:
   - Select two large prime numbers \( p \) and \( q \).
   - Calculate \( n = p \times q \), which will be used as the modulus.
   - Compute the totient \( \phi(n) = (p - 1)(q - 1) \).
   - Choose a public exponent \( e \) such that \( e \) is coprime with \( \phi(n) \).
   - Compute the private key \( d \), which is the modular inverse of \( e \) mod \( \phi(n) \).

2. Encryption:
   - Convert the plaintext message \( M \) into a numerical form \( m \) (such that \( 0 \le m < n \)).
   - Compute the ciphertext \( c \) using the formula: \( c = m^e \mod n \).

3. Decryption:
   - Use the private key \( d \) to recover \( m \) from \( c \) using: \( m = c^d \mod n \).
   - Convert \( m \) back into the original message \( M \).

Step 4: Mathematical Representation  
- Encryption: \( E(m) = m^e \mod n \)
- Decryption: \( D(c) = c^d \mod n \)

Step 5: **Security Foundation  
The security of RSA relies on the difficulty of factoring large numbers; thus, choosing sufficiently large prime numbers for \( p \) and \( q \) is crucial for security.

## Program:


    #include <stdio.h>

    int power(int base, int exp, int mod)
    {
    int result = 1;

    for (int i = 0; i < exp; i++)
        result = (result * base) % mod;

    return result;
    }

    int main()
    {
    int p = 3, q = 11;
    int n, phi;
    int e = 3, d = 0;
    int message = 4;
    int encrypted, decrypted;

    n = p * q;
    phi = (p - 1) * (q - 1);

    for (int i = 1; i < phi; i++)
    {
        if ((e * i) % phi == 1)
        {
            d = i;
            break;
        }
    }

    printf("Public Key: (%d, %d)\n", e, n);
    printf("Private Key: (%d, %d)\n", d, n);

    encrypted = power(message, e, n);

    printf("Original Message: %d\n", message);
    printf("Encrypted Message: %d\n", encrypted);

    decrypted = power(encrypted, d, n);

    printf("Decrypted Message: %d\n", decrypted);

    return 0;
    }





## Output:
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/3b2f51e9-611c-4cca-b325-86e84dd40eb5" />
<img width="681" height="765" alt="image" src="https://github.com/user-attachments/assets/55529456-2785-45c8-81d6-3aef23fbb00b" />



## Result:
 The program is executed successfully.

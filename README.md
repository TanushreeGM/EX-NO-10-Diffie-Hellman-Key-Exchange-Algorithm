# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm

## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 

## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:
```
#include <stdio.h>
int main()
{
int p = 23, g = 5;
int a = 6, b = 15;
int A = 1, B = 1;
int key1 = 1, key2 = 1;
// Calculate public keys
for(int i = 0; i < a; i++)
A=(A*g) %p;
for(int i = 0; i < b; i++)
B =(B *g)%p;
printf("Alice's Public Key: %d\n", A);
printf("Bob's Public Key: %d\n", B);
// Calculate shared secret keys
for(int i = 0; i < a; i++)
key1 = (key1 * B) % p;
for(int i = 0; i < b; i++)
key2 = (key2 * A) % p;
printf("Alice's Shared Key: %d\n", key1);
printf("Bob's Shared Key: %d\n", key2);
return 0;
}
```


## Output:
<img width="123" height="59" alt="image" src="https://github.com/user-attachments/assets/7717b511-03d3-49db-98f4-5a5c3f0a78c9" />



## Result:
  The program is executed successfully


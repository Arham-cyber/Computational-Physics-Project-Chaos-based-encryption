## Contents

- **`chaos_encryption.ipynb`**: uses the logistic map to encrypt messages, increasing in complexity step by step.

## Tasks

The main task and **final deliverable** is to create a **GitHub repository** containing an **encryptor and decryptor** based on a chaotic system of your choice (I suggest trying something other than the logistic map). It should implement:

- **keystream generation**
- a **nonce**
- some form of **tamper detection**
- **tests of your cipher**: plot byte histograms, calculate Shannon entropy and check key sensitivity

The repository should also contain a **README** that includes:

- an explanation of how your code works
- the chaotic system you used
- an **encrypted message** for others to decipher as a challenge

> **Deadline for the main task: Wednesday, 6 January 2027.**

> **Important:** do not leak your key in the repository! Check your code, notebook outputs and commit history before pushing.

### Extra theory tasks

1. Research how **asymmetric encryption** works.
2. Research how **SHA-256** and **RSA** work.
3. Why does **reusing a nonce** break a stream cipher?
4. How is **HMAC** built, and why isn’t `hash(key + message)` always safe?
5. How does **Diffie–Hellman key exchange** work, and how can a man-in-the-middle attack it?

### Extra coding tasks

1. Implement **chaotic asymmetric encryption** using **Chebyshev polynomials**.
2. **Break a weak cipher:** recover a short key (such as a 4-digit number) by brute force. You can try this on the early stages of the example notebook and also on your own code.
3. **Key reuse attack:** encrypt two messages with the same keystream and recover information from them.
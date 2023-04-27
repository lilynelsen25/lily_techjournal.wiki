# Hashing Lab

## Description:

Learn how different hash functions produce a unique fixed string of data that should always match as long as the data doesn't change. Demonstrate how use of keyed-hash message authentication code (HMAC) increases the strength of hash functions by requiring a password. (NOTE that the HMAC password is only known by those involved in the sharing of the sensitive information).

## Lab Work:

1. Open a browser to : https://defuse.ca/checksums.htm
> Enter the following phrase into the text area (include the period at the end)
> Cryptography is as much fun as a person can have.

2. Click "Calculate Checksums" Copy the MD5, SHA-1, and SHA-256 checksums into the answer sheet.
> 3039e528c263b35efc2b1e0ec28f1ae8

> 9a0c48c831049492f8bb6e27ac213e5bbcb784e3

> 5b8623eff5d52583b30b393f7e2dcc8a21253cc57b38b3b5e1e7c5b2da997a2f

3. Change the phrase you typed in by removing the first r from Cryptography and click "Calculate.” Copy the MD5 checksum into the answer sheet

> 5ea103e2d823eed08c4296d1346c86fc

4. Change the letter back and recalculate Copy the MD5 checksum into the answer sheet. The hash should be the same as the first.

> 3039e528c263b35efc2b1e0ec28f1ae8

5. Now try something subtler. Change the C in Cryptograph to lower case. Recalculate and copy into the hash

> 46bcc2e1a9e6edb754445b315f391a6e

6. Open the website http://beautifytools.com/hmac-generator.php. Copy the same phase into the text box.

> 7ffada546ed98b100242d92a21edbeee

> aa33229f4847034ed5011ddc7205b872

7. Type a random string of text in the box "Key" that is displayed when you clicked on HMAC. Be sure your key is different than your neighbor.
> Is your HMAC checksum the same as your neighbor? Why or why not?

9. Both of you type in:
> "SEC250" As the HMAC key.

Is the checksum the same for you and your partners? Why or Why not?
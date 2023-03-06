1. install putty
2. open up puttygen, generate key
3. put pubkey and privkey in folder, copy plain text to put into authorized_keys
4. using putty ssh into box normally with password
5. run `sudo chmod 700 ~/.ssh` then `sudo nano ~/.ssh/authroized_keys` and paste the copied plain text
6. run `sudo chown ryan:ryan ~/.ssh -R` and finnally `sudo chmod 600 ~/.ssh/authorized_keys`
7. restart sshd, go back into putty SSH >> Auth >> credentials >> put private key from folder
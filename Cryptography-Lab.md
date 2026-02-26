# Objective:
#### To better understand hashing, public and private keys, and other cryptographic methods by using them.
# Instructions:
## Part 1 - Hashes
1. Go to [this website](https://gchq.github.io/CyberChef/).
2. Under “Input,” type `Cryptography is as much fun as a person can have!`.
3. Using the search tool, find hashes of the text for the requested algorithms by dragging the operations into the “Recipe” box. An example using Argon2 is below.

<img width="910" height="629" alt="{60F6414B-673B-4511-9A1D-66E6D17C4A32}" src="https://github.com/user-attachments/assets/d5ba7e61-c02d-4043-80af-1de39429ca31" />

**Deliverable 1** 

<img width="395" height="299" alt="{9ABDE241-D8AD-4DF0-9B35-35CC87CE1BDF}" src="https://github.com/user-attachments/assets/9f54d322-0f86-4e23-9208-5d425c42c7db" />

4. Now we’ll check the integrity of a file using hashes. On your Kali VM, download “Installer” at [This website](https://www.kali.org/get-kali/#kali-installer-images).
5. Once that file is done downloading, open a terminal and cd to `/Downloads`.
6. Run `ls` to make sure that the file is there.
7. Now, run the command `sha256sum` followed by the name of the file. This should show you the file’s SHA256 hash.
8. Now click the “sum” button on the site you downloaded the file from.
**Deliverable 2** 

<img width="1240" height="420" alt="{3E5416FF-5039-4F10-BB2D-9E986F9155C6}" src="https://github.com/user-attachments/assets/ba79ad5e-d7ce-406b-ade0-042b6be11f02" />

Both hashes match because they are the same file and it has not been edited or tampered with yet therefore the information on the copy in my machine and the one on the kali website is the same 

## Part 2 - Base64
1. On your Kali VM, Create two text files in the `/Desktop` directory using `nano`.
2. Name these text files part1.txt and part2.txt  
3. In the first file add the text: `YUhSMGNITTZMeTlsYmk1M2FXdHBjR1ZrYVdFdWIzSm5MM2Rw`
4. In the second text file add the text: `YTJrdlEyOXRjSFYwWlhKZmMyVmpkWEpwZEhrPQ==`

 
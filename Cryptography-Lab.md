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
**Deliverable 3** 

<img width="414" height="131" alt="{1727F129-7183-4446-9D53-099C24CFA728}" src="https://github.com/user-attachments/assets/c19862b6-60bd-4145-a700-568763ba6280" />

5. Open a terminal window and navigate to your `/Desktop` directory where your files were created
6. Using the built in base64 command to decode these parts, type the command `base64 -d` followed by the filename followed by an `>` and an output file name
7. Do the same for the other file
**Deliverable 4**

<img width="353" height="123" alt="{0DD3D574-F63D-423A-B56D-2E161A1529DC}" src="https://github.com/user-attachments/assets/5f5e51c0-9449-4974-bd91-22d1c2bac360" />

8. You might notice they still seem encoded; these pieces might be double encoded!
9. Use the same methods to decode your file a second time
**Deliverable 5 & 6**

<img width="341" height="123" alt="{D3E2244E-EC05-4F78-B92B-4FC89CB0FAED}" src="https://github.com/user-attachments/assets/336c2ed8-87f8-4488-903a-6b3c60ca7635" />

It seems like these two files are part of a URL for a wikipedia computer security article. ThE URL is split amongst both files

10. Open a browser of your choice and now use the url pieces from both your files to find the website 
**Deliverable 7:**

<img width="1150" height="692" alt="{890ED62E-C691-4795-ADA9-B5B53C9BBB36}" src="https://github.com/user-attachments/assets/934a294e-0c3f-4b24-aea3-525919c48fea" />


## Part 3 - XOR
1. In your browser, open https://gchq.github.io/CyberChef/. 
2. On your desktop, create a file named “secret.txt”. Add the following to the contents: `fDK|JPa@FW\UQh@`
**Deliverable 8**
 
<img width="625" height="185" alt="image" src="https://github.com/user-attachments/assets/e04d0b34-1202-4602-bb7a-3dd7ec43c5fc" />

3. In Cyberchef, select the option “Open File as Input”. This is located in the top left.
4. From here, select “XOR Brute Force” and add it to the Recipe column.  Ensure that the Key Length is set to 1.
**Deliverable9**

<img width="234" height="26" alt="image" src="https://github.com/user-attachments/assets/84ab994f-5d29-4841-831a-4928dc94545f" />

5. Select `Clear Input and Output`, then select `Clear Recipe`.
6. From operations, select `XOR` and drag it to the Recipe Column.  
7. For the Key, select `HEX` and type 250. Keep the scheme as Standard. Inside Input, type `Cryptography is fun`.
**Deliverable 10**

<img width="550" height="371" alt="{031BC661-EDFD-4221-B056-79DC72442460}" src="https://github.com/user-attachments/assets/4b4745a9-e750-4385-9fa4-f2d723f6e830" />

## Part 4 - Public and Private Keys
1. On your Windows 10 VM, go to [This site](https://www.gpg4win.org/). Click on the green download box, then select the $0 option. By default, the website will attempt to get you to pay.
2. When installing Gpg4win, be sure to select all of the components. 
3. Once the installation is complete, open Kleopatra. Look under the File tab, then select the option `NewOpenPGP`. 
4. Enter your name and email address, ensure the option for a passphrase is selected, then click `OK`. 
5. You’ll be prompted to create a password for the key. Ensure that you will not forget it, nor will it be lost. 
**Deliverable 11**

<img width="948" height="258" alt="{E0B6C613-5961-4887-A88F-6FDFA8420574}" src="https://github.com/user-attachments/assets/1b9ac5c9-7108-406f-a2a7-6f71527c9aaa" />


6. Under File, select the option to backup your Secret Keys, then save your secret key to the Desktop. Name the file your first and last name, formatted as `First_Last_SECRET`. Save it.
**Deliverable 12** 

<img width="200" height="124" alt="{10CCBF13-86E2-420C-BAD1-4A16694BA99E}" src="https://github.com/user-attachments/assets/12ed1e03-f315-4540-a425-c31ba8e1fffb" />

7. From here on, you’ll need a partner for the task. 
8. Export your public key (name it `firstname_lastname_PUBLIC`), then send it to your partner.
**Deliverable 13**
Nad's key shared with me:

<img width="373" height="230" alt="{5842BB1E-B05A-44E3-B269-266160EBF0BF}" src="https://github.com/user-attachments/assets/963a06c1-da85-4bb3-9c0b-bc548d29d95c" />

my key shared with Nad:
<img width="421" height="417" alt="image" src="https://github.com/user-attachments/assets/d11bf1cc-b312-4e98-9b57-3b8101e8eef0" />

9. To add your partner’s public key to your program, go under File and select the option “Import”. 
**Deliverable 14**

<img width="926" height="128" alt="{6B2F6DEF-6D77-4072-8BC6-3C49D9A8D473}" src="https://github.com/user-attachments/assets/74f70889-21d6-4124-b499-d8e7f0ceb78f" />


10. Create a text file and add a message saying hi to your partner. Then, use Kleopatra’s “Sign/Encrypt” feature to encrypt it with your message.
11. When encrypting, ensure that you’ve selected your partner under “encrypt for others”. If the field is blank, they will not be able to read your message!
12. Send your partner the encrypted message.
**Deliverable 15** 

<img width="726" height="499" alt="{DE75F3E7-A6EA-4297-974B-B769B4E051C9}" src="https://github.com/user-attachments/assets/b9af76ad-bba9-4b3b-958b-71ea71adca13" />


13. In Kleopatra, select the `Decrypt` option. Ensure you’ve selected your partner’s public key to be able to decrypt the message.
**Deliverable 16**: Show a screenshot of the decrypted message!

<img width="548" height="429" alt="{F3025834-8FF3-455B-BED4-EC4663054E5E}" src="https://github.com/user-attachments/assets/dc3bb849-9600-4b36-97f4-6f802f1a7c20" />

# -Networkwalks-Week3-Password-Cracking
"Week 3 - Password Cracking with Networkwalks Tools and Hash Extraction."
# 🔐 Week 3 - Password Cracking & Hash Extraction

This repository contains my documentation and practical work for **Week 3 of the Networkwalks Cybersecurity Internship (Batch B084)**. 

## 🎯 Project Objective
The goal of this lab was to understand how password cracking works by extracting hashes from encrypted PDF files and recovering the passwords using dictionary attacks.

## 🛠️ Tools Used
* **Networkwalks Hash Calculator:** To extract the crackable hash from the encrypted PDF.
* **Networkwalks Password Cracker:** To perform a dictionary attack and recover the password.

## 🚩 Lab Execution & Findings

1. **Hash Extraction:** Uploaded the locked PDF (`My Locked PDF1.pdf`) to the Hash Calculator and extracted the `$pdf$` hash.
2. **Password Cracking:** Inputted the hash into the Password Cracker tool. 
3. **Result:** Successfully cracked the password (`password1`) using a built-in dictionary list.
4. **Flag Captured:** Opened the PDF using the cracked password and successfully captured **Flag 1**: `nw{networkwalks_flag1_itr_270521_1}`.

## 📊 Evidence
All relevant screenshots, including the hash extraction, successful cracking, and the captured flag, are uploaded in this repository.

## ⚠️ Disclaimer
This project was conducted in a controlled environment for educational purposes only. All testing was authorized by Networkwalks.

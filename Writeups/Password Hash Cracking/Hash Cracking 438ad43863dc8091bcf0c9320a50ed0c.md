# Hash Cracking

A very simple yet thought provoking exercise requiring the use of the -h flag and man pages to find the correct syntax for commands.

Tools used:

- John The Ripper
- Hashcat
- CrackStation
- hashid

## MD5

echo 48bb6e862e54f2a795ffc4e541caed4d > md5.txt

└─$ john  --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt MD5.txt --fork=8

cracked = “easy”

## SHA1

echo CBFDAC6008F9CAB4083784CBD1874F76618D2A97 > SHA1.txt

└─$ john  --format=raw-SHA1 --wordlist=/usr/share/wordlists/rockyou.txt SHA1.txt

cracked = “password123”

## SHA256

echo 1C8BFE8F801D79745C4631D09FFF36C82AA37FC4CCE4FC946683D7B336B63032 > SHA256.txt

└─$ john  --format=raw-SHA256 --wordlist=/usr/share/wordlists/rockyou.txt SHA256.txt

cracked = “letmein”

## bycrypt

echo $2y$12$Dwt1BZj6pcyc3Dy1FWZ5ieeUznr71EeNkJkUlypTsgbX1H68wsRom > bycrypt.txt

└─$ john --format=bcrypt --mask=?l?l?l?l /home/kali/Documents/bycrypt --fork=4

cracked = “bleh”

## md4

echo 279412f945939ba78ce0758d3fd83daa > md4.txt

crackstation 

└─$ john --format=raw-md4 --wordlist=/usr/share/wordlists/rockyou.txt md4.txt --fork=8
(Command from john failed, more research in md4 format needed.)

cracked = “Eternity22”

## SHA256 (again)

echo F09EDCB1FCEFC6DFB23DC3505A882655FF77375ED8AA2D1C13F640FCCC2D0C85 > sha256_2.txt

└─$ john  --format=raw-SHA256 --wordlist=/usr/share/wordlists/rockyou.txt SHA256._2.txt

cracked = “paule”

## NT

echo 1DFECA0C002AE40B8619ECF94819CC1B > NT

└─$ john --format=NT --wordlist=/usr/share/wordlists/rockyou.txt NT

cracked = “n63umy8lkf4i”

## SHA512crypt

echo Hash: $6$aReallyHardSalt$6WKUTqzq.UQQmrm0p/T7MPpMbGNnzXPMAXi4bJMl9be.cfi3/qxIf.hsGpS41BqMhSrHVXgMpdjS6xeKZAs02. > salt1

└─$ hashcat -m 1800 -a 0 salt1 /usr/share/wordlists/rockyou.txt

cracked = “waka99”

## HMAC-SHA1

echo e5d8870e5bdd26602cab8dbe07a942c8669e56d6:tryhackme > HMAC.txt

└─$ hashcat -m 160 -a 0 HMAC.txt /usr/share/wordlists/rockyou.txt

cracked = “481616481616”

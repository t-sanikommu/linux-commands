File & Directory Commands
ls
ls -l
ls -a
pwd
cd /path
mkdir foldername
rmdir foldername
rm file
rm -rf folder

File Creation & Editing
touch file.txt
vi file.txt
nano file.txt
cat file.txt
less file.txt
head file.txt
tail file.txt

File Permissions
chmod 777 file
chmod 755 file
chmod u+x script.sh
chown user:group file
ls -l


Permission values:

7 = read + write + execute

6 = read + write

5 = read + execute

4 = read

Package Management (Amazon Linux / RHEL)
sudo yum update -y
sudo yum install git -y
sudo yum install nginx -y

Package Management (Ubuntu)
sudo apt update
sudo apt install git -y

User Management
whoami
id
sudo useradd username
sudo passwd username
sudo userdel username

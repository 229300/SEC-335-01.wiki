1. Check user
* whoami
2. Add my user
* sudo adduser daniel
* Type password
3. Give my account administrative/sudo privileges:
* sudo usermod -aG sudo daniel
4. Check the sudo group
* getent group sudo 
5. Logout and Login as my new account
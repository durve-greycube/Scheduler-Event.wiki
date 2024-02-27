## Installation Steps for version 15 frappe bench : 

#### Pre-Requisites : 

* Python 3.11+
* Node.js 18+
* Redis-server v=7.0.16
* pip3 20+

#### Steps :

1. Import the Python repository with the most up-to-date stable releases.
```
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt update
```
2. Install Python 3.11
```
sudo apt install python3.11
python3.11 --version
```
3. Install python-dev
```
sudo apt install python3.11-dev
```
4. Install virtualenv
```
sudo apt install python3.11-venv
```
5. Install python distutils
```
sudo apt install python3.11-distutils
```
6. Install pip3 latest version
```
wget https://bootstrap.pypa.io/get-pip.py && python3.11 get-pip.py
```
7. Initilise the frappe bench & install frappe latest version
```
bench init v15-bench --frappe-branch version-15 --python python3.11
```

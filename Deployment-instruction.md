
Following code are all in the terminal.
# 1. Install python (3.6) and pip3
## Ubuntu
```
sudo apt-get update && sudo apt-get install python-pip3
```
## MacOS
Download python3 from [this website](https://www.python.org/downloads/mac-osx/) and install it.
```
# 2. download and install pip
curl -O https://bootstrap.pypa.io/get-pip.py
python3 get-pip.py
```
# 3. Install django
```
pip3 install django
pip3 install requests  lxml  django-table2
```
# 4. clone the project 
Use git to get the latest release on master branch.
```git
git clone https://github.com/ZhangDubhe/django-test-livebook.git
```

### 4. runserver
```bash
cd django-test-livebook/collection
python3 manage.py runserver
```

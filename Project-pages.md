# Installing packages
## MU 
We will use the following code to install [pip](https://pip.pypa.io/en/stable/) and [flask[(https://flask.palletsprojects.com/en/1.1.x/). We will talk about these two packages in class. You should use these installation options carefully when running from MU. 

```python 
import requests
import subprocess
import sys

def download_pip():
    file_url = 'https://bootstrap.pypa.io/get-pip.py'
    response = requests.get(file_url)
    with open('get-pip.py', 'w') as file:
        file.write(response.text)
    output = subprocess.check_output([sys.executable, "get-pip.py"])
    for line in output.splitlines():
        print(line.decode("utf-8"))

def install(package):
    python_exec = sys.executable
    output = subprocess.check_output([python_exec, "-m", "pip", "install", package], shell=True)
    for line in output.splitlines():
        print(line.decode("utf-8"))

download_pip()
install("flask")
```
## Pycharm 
We will go through package installation for pycharm in the class. 
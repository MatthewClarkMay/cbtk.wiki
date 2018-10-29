Download project repo
```
git clone https://github.com/matthewclarkmay/cbtk
```
If pip3 not installed, install it
```
sudo apt install python3-pip
```
If pipenv not installed, install it
```
sudo pip3 install pipenv
```
Install project via pipenv - If the version of Python 3 is out of date you will need to install the correct Python version or manually change the version value in Pipfile. I usually just change the version number in Pipfile, delete Pipfile.lock, and then install the environment (Pipfile.lock will regenerate)
```
cd cbtk
pipenv install
```
Activate virtual environment
```
pipenv shell
```
(OPTIONAL) If you do not want to use pipenv, you can install requirements using pip3 and the requirements.txt file like so, but this will not ensure the proper Python 3 version number.
```
sudo pip3 install -r requirements.txt
```
Configure cbapi credentials for each platform - If you have moved the UI/API port from standard 443 to another, 8443 for example, you will have to include this at the end of your server URL (https://carbonblack.mydomain.com:8443). These credentials are stored at `~/.carbonblack/credentials.response`.
```
cbapi-response configure
```

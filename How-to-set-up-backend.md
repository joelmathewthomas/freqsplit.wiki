## # Setting up backend
## Step 1: Install the django module
```bash
 pip install django
```
## Step 2: Install Redis
### First, install Redis from the official Arch Linux repositories
```bash
sudo pacman -S redis
```
## Step 3: Start and Enable Redis Service
```bash
sudo systemctl start redis
sudo systemctl enable redis
```
### Check the status to make sure Redis is running:
```bash
sudo systemctl status redis
```
## Step 4:  Install Celery and Redis Dependencies
```bash
pip install celery redis
```
## Step 4: Export django setting module 
```bash
export DJANGO_SETTINGS_MODULE=backend.settings                                       
```
## Step 5: Export separation module 
```bash
export PYTHONPATH="/home/karthikeyan/code/MainProject/freq-split-enhance:$PYTHONPATH"
```
## Step 6: Start celery in separate terminal
```bash
celery -A celery_app worker --loglevel=info  
```
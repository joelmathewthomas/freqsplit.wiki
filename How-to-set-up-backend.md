# Setting up backend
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
### 0 Ensure you have Python 2.X, git, and pip installed on your machine

### 1 Install Django, python-dev, libpq-dev and Virtualenv

apt-get install python-dev libpq-dev

pip install django virtualenv

### 2 Clone the repository

Via https

    git clone https://github.com/JWeesner/DjangoMetrics.git

or via ssh

    git clone git@github.com:JWeesner/DjangoMetrics.git

### 3 Install dependencies
On the project root there is a requirements.pip file

    pip install -U -r requirements.txt

**Note:** If you are having problems with Pillow installation try to apt-get install libjpeg62-turbo-dev and then attempt step 3 again.

### 4 Database setup

I have included an sqlite bootcamp.db file with sample data for the webapp. If you wish to use a fresh db or a non sqlite database you will have to edit the database variable in both the ".env" file in the root directory(DjangoMetrics/.env) and the settings.py file in the bootcamp directory(/DjangoMetrics/bootcamp/settings.py).

### 5 Syncdb (Only needed if not using included database)
 
    python manage.py migrate

### 6 Run

    python manage.py runserver

### 7 Log in

If using the included database file you may sign in under sample user "jake" with password "bingo". Otherwise, follow the account creation link.
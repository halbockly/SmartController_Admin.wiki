`sudo apt install nginx-full
sudo apt install python3-pip python3-dev
sudo apt install virtualenv

git clone https://github.com/halbockly/SmartController_Admin.git
cd SmartController_Admin

virtualenv -p python3 venv
source venv/bin/activate

pip install uwsgi flask
pip install jinja2

python3 index.py

uwsgi --socket 0.0.0.0:8080 --protocol=http -w index:app

deactivate


nano scadmin.ini
-----------------------------------------------
[uwsgi]
module = index:app

master = true
processes = 5

socket = scadmin.sock
chmod-socket = 660
vacuum = true

die-on-term = true
-----------------------------------------------


sudo nano /etc/systemd/system/scadmin.service
-----------------------------------------------
[Unit]
Description=uWSGI instance to serve myproject
After=network.target

[Service]
User=pi
Group=www-data
WorkingDirectory=/home/pi/SmartController_Admin
Environment="PATH=/home/pi/SmartController_Admin/venv/bin"
ExecStart=/home/pi/SmartController_Admin/venv/bin/uwsgi --ini scadmin.ini

[Install]
WantedBy=multi-user.target
-----------------------------------------------

sudo systemctl start scadmin
sudo systemctl enable scadmin

sudo nano /etc/nginx/sites-available/scadmin
-----------------------------------------------
server {
    listen 80;

    location / {
        include uwsgi_params;
        uwsgi_pass unix:/home/pi/SmartController_Admin/scadmin.sock;
    }
}
-----------------------------------------------


sudo ln -s /etc/nginx/sites-available/scadmin /etc/nginx/sites-enabled
sudo rm -f /etc/nginx/sites-enabled/default

sudo nginx -t

sudo systemctl restart nginx
`

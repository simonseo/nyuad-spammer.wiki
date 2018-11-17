## First things first
1. Clone repo

## For the DB server, Scrapper, Duo authenticator
1. Go into the directory and setup virtualenv `python3 -m venv .` or `virtualenv .` 
1. Download chrome webdriver and put into virtualenv's `bin/` folder.
2. `pip3 install -r requirements.txt`
3. Make new QR code in start.nyu.edu > MFA settings > add new device
4. copy + paste the QR code address into terminal: `python3 spammer/duo/duo.py https://api-blahblahblabh.duosecurity.com/frame/qr?value=blahblah-blahblah` this creates `secrets.json` in Duo directory.
5. duplicate `secrets.example.py` as `secrets.py` and save your NYU credentials
6. Run DB server by going into `flask/` and run `python3 flaskapp.py`
7. Run Scrapper by going into `spammer/scrapper/` and run `python3 scrapper.py`

## For Facebook Chatbot server
1. ??? Maybe install npm packages
1. Install ngrok and optionally, sign up on their website to get unlimited hours

## For Facebook Chatbot Frontend
1. Create a FB page
1. ???
[How to add a new device on NYU MFA](https://www.nyu.edu/life/information-technology/getting-started/netid-and-password/mfa.html) You need to go to start.nyu.edu in order to add new devices. 

Duo supports these 4 types of devices
*  Mobile phone RECOMMENDED
*  Tablet (iPad, Nexus 7, etc.)
*  Landline
*  [U2F token](https://guide.duo.com/u2f)

We will probably need to use [HOTP/TOTP](https://duo.com/product/trusted-users/two-factor-authentication/authentication-methods/totp). We need to create a script that takes a valid identity of one of us (ex. Simon) and generate OTPs every time we visit an NYU website.

Click add new device and click Tablet > Android. If you tell it that you have Duo mobile installed, it will give you a QR code. Open it to see your activation code. The URL will also tell you the hostname. It seems like ours is `https://api-e4c9863e.duosecurity.com` Try opening `https://api-e4c9863e.duosecurity.com/auth/v2/ping` or replace the hostname with something from your browser. This is the only method we can access without a proper signature. See [here](https://duo.com/docs/authapi#authentication) to see how to create a proper signature.
* V2 of [Duo API](https://duo.com/docs/authapi) 

The following repository shows an example of automated login via Duo. (There's a fork of the repo on Simon's profile) [This script](https://github.com/revalo/rfp-bot/blob/master/rfp_service.py) provides a function that uses Selenium webdriver to log in to a private page on a school website. After inputting username and password, it uses a [Duo](https://github.com/revalo/rfp-bot/blob/master/duo.py)
* This repo requires [pyotp](https://pyotp.readthedocs.io/en/latest/#quick-overview-of-using-one-time-passwords-on-your-phone) and [Selenium](http://selenium-python.readthedocs.io/)
* This repo was written in Python2 and refers to outdated API of most of the libraries.

In the `[duo.py](https://github.com/revalo/rfp-bot/blob/master/rfp_service.py#L30)` file, creating passcodes require `duo_secret` and `duo_count`. `DUO_SECRET` is imported in the main via `secret.py`. I do not know how to get a duo secret and there are other things like `keys.json` of which the content and structure is unclear.

JSON to announcements (https://students.nyuad.nyu.edu/apps/announcements/index?query=&topics=&active=1&skip=0&_=1522570007928) does not require any visual browsers. The standard login page for NYU does not either. Duo might, but I think we can just send the following request to Duo even without a browser. 

```
POST /frame/prompt HTTP/1.1
Host: api-e4c9863e.duosecurity.com
Connection: keep-alive
Content-Length: 218
Pragma: no-cache
Cache-Control: no-cache
Accept: text/plain, */*; q=0.01
Origin: https://api-e4c9863e.duosecurity.com
X-Requested-With: XMLHttpRequest
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_6) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/64.0.3282.186 Safari/537.36
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Referer: https://api-e4c9863e.duosecurity.com/frame/prompt?sid=ZmM5NzA1OWFiY2VjNDlhZWE3YTljMWE1MzkzODY0YzY%3D%7C91.230.41.206%7C1522577086%7Cfdcccaf8a1bde9901dab97e76e40179ed7ba0424
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9,ko;q=0.8
Cookie: trc|DUIFG91EE73ETH540FYN|DATQFA4Z0RXIV5OAJVKZ=EPRGNOAHQSN23AHAYV96
```

If we do require a visual browser, we need a [headless browser](https://stackoverflow.com/a/10399597)
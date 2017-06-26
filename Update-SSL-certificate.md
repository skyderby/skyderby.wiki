To renew certificate issue the following command:
```
docker run --rm --volumes-from  skyderby_app_1 -v /etc/letsencrypt:/etc/letsencrypt certbot/certbot certonly --webroot --email skyksandr@gmail.com -d skyderby.ru -d www.skyderby.ru -w /opt/app/public
```

When it finish - restart web container.
# Help topics

## Cannot generate the VAPID keys automatically

This happens if you have PHP <= 7.2 and miss the `gmp` extension. Perfecty Push will be disabled until you solve it. The recommended option is to either upgrade PHP or install and enable the `gmp` extension, however you can generate the VAPID keys manually.

To generate the VAPID keys manually using `openssl`:

```bash
openssl ecparam -genkey -name prime256v1 -out private_key.pem
openssl ec -in private_key.pem -pubout -outform DER|tail -c 65|base64|tr -d '=' |tr '/+' '_-' >> public_key.txt
openssl ec -in private_key.pem -outform DER|tail -c +8|head -c 32|base64|tr -d '=' |tr '/+' '_-' >> private_key.txt
```

Once you've created them, set these values in Perfecty Push > Settings > Vapid Private Key / Vapid Public Key.

## Better performance

For better performance we recommend enabling the `gmp` extension (GNU Multiple Precision).

## Install the gmp extension

In Ubuntu you would do:

```bash
sudo apt-get install php7.2-gmp

# then restart apache with
sudo service apache2 restart

# or php-fpm (nginx)
sudo service php-fpm restart
```
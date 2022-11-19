## Assumptions
* TLS certs are being stored on the prod Debian server and mounted to a Docker container at runtime.
* `certbot` is already installed on the prod server. If not, see the [Certbot instructions](https://certbot.eff.org/instructions?ws=other&os=debianbuster).

## Notes
* I am thinking it is probably better to run certbot & get certs on my local development machine rather than the prod server. This would help [avoid clutter on the prod server](./Clear-prod-server-disk-space), and simplify the renewal process a bit.
* This process is in need of automation. I should set up a test server to experiment. See [Cerbot instructions](https://certbot.eff.org/instructions?ws=other&os=debianbuster).

## Instructions

1. On the prod server, in bash: `sudo certbot certonly --manual`.

    When prompted for domain names, enter `blinkies.cafe,www.blinkies.cafe`

    Certbot will respond with a data string and a URL to put it at, like this:

    ```
    amy@blinken:~$ sudo certbot certonly --manual
    [sudo] password for amy: 
    Saving debug log to /var/log/letsencrypt/letsencrypt.log
    Please enter the domain name(s) you would like on your certificate (comma and/or
    space separated) (Enter 'c' to cancel): blinkies.cafe,www.blinkies.cafe
    Requesting a certificate for blinkies.cafe and www.blinkies.cafe

    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    Create a file containing just this data:

    u5THNGTEOrqjVh_ImFL2n5aMSsvEBdnDeFlYOtWxJA8.4w15TVpvEySKY8ZLzTFjnFsM4AKdcZwl2yOxo4kUaqk

    And make it available on your web server at this URL:

    http://blinkies.cafe/.well-known/acme-challenge/u5THNGTEOrqjVh_ImFL2n5aMSsvEBdnDeFlYOtWxJA8

    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    Press Enter to Continue
    ```

2. In your local code, open `src/server/routes.js`.

    Add a route for the given URL, which sends the given data, like this:

    ```js
    router.get(
        '/.well-known/acme-challenge/u5THNGTEOrqjVh_ImFL2n5aMSsvEBdnDeFlYOtWxJA8',
        function(req,res){
            res.end('u5THNGTEOrqjVh_ImFL2n5aMSsvEBdnDeFlYOtWxJA8.4w15TVpvEySKY8ZLzTFjnFsM4AKdcZwl2yOxo4kUaqk')
        }
    );
    ```
    Save `routes.js`.

3. In local shell, build & push the Docker image using `./blt.sh --build --push`.

4. On the prod server, open a new shell using `./blt.sh --pull --run`.

    Test the URL to confirm it has the correct data.

5. In the prod shell running `certbot`, press `Enter`.

6. `certbot` will respond with a second data/URL pair. Repeat steps 2-5. Make a new route; do not overwrite the first one.

7. After `certbot` confirms the second data/URL pair, it will send a new certificate. Look in `/etc/letsencrypt/archive`.

8. Update the code to use the new certs:
    * In the blinkies.cafe code, update `server.js` to use the new `privkey*.pem` and `fullchain*.pem` filenames if needed.

        ```js
        const options = global.prod ? {
          key: fs.readFileSync('certs/privkey1.pem'),
          cert: fs.readFileSync('certs/fullchain1.pem')
        } : {};
        ```

    * On the prod server, update the `blt.sh` script so that the `--run` command mounts the correct cert directory (e.g. `/etc/letsencrypt/archive/www.blinkies.cafe` vs. `/etc/letsencrypt/archive/blinkies.cafe-0001`) if needed.

9. Delete the new routes from `routes.js`.

10. In local shell, build & push Docker image again using `./blt.sh --build --push`.

    In prod shell, pull & run Docker image again using `./blt.sh --pull --run`.

11. Verify that the new certificate is being used.

    Schedule next certificate renewal 1 month before expiry date.
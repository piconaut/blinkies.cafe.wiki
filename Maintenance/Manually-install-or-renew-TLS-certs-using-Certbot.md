## Notes
* Certbot runs & gets certs on the local development machine. Then, they are copied to the `certs/` directory, which is private via `.gitignore`. The certs are then included when building the docker image. This helps [avoid clutter on the prod server](./Clear-prod-server-disk-space), and simplifies the renewal process.
* Because the private key is baked into the image, the `piconaut/blinkies.cafe` Docker Hub repo **must stay private**.
* This process is in need of automation. I should set up a test server to experiment. See [Cerbot instructions](https://certbot.eff.org/instructions?ws=other&os=debianbuster).

### Windows workstation
* Run `certbot` in the **Debian WSL** distro (it isn't installed natively on Windows).
* **Start Docker Desktop before starting `certbot`.** Launching Docker Desktop restarts the WSL VM, which kills a running `certbot` session. (If that happens, just rerun `certbot` - Let's Encrypt reuses the pending challenges, so the data/URL pairs will be the same.)
* `blt.sh` uses `sudo docker`, which doesn't exist in Git Bash. On Windows, run the docker commands directly instead:
    * `./blt.sh --build` → `docker build . -t piconaut/blinkies.cafe`
    * `./blt.sh --push` → `docker push piconaut/blinkies.cafe:latest`
* Make sure Docker Desktop is signed in to Docker Hub before pushing, otherwise the push fails with `push access denied`.

## Instructions

1. Start Docker Desktop (see notes above).

2. On local workstation, in bash (WSL Debian on Windows):

    ```
    sudo certbot certonly --manual -d blinkies.cafe -d www.blinkies.cafe
    ```

    Certbot will respond with a data string and a URL to put it at, like this:

    ```
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    Create a file containing just this data:

    u5THNGTEOrqjVh_ImFL2n5aMSsvEBdnDeFlYOtWxJA8.4w15TVpvEySKY8ZLzTFjnFsM4AKdcZwl2yOxo4kUaqk

    And make it available on your web server at this URL:

    http://blinkies.cafe/.well-known/acme-challenge/u5THNGTEOrqjVh_ImFL2n5aMSsvEBdnDeFlYOtWxJA8

    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    Press Enter to Continue
    ```

3. Press `Enter` **once**. Certbot will show a second data/URL pair (for `www.blinkies.cafe`). **Do not press `Enter` again yet** - Let's Encrypt only validates after the last challenge is confirmed, so both routes can go out in a single deploy.

4. In your local code, open `src/routes.js`.

    Add a route for each URL, which sends the given data. Put them **above** the `// error codes` 404 handler, like this:

    ```js
    // acme challenges (temporary, remove after cert renewal)
    router.get("/.well-known/acme-challenge/u5THNGTEOrqjVh_ImFL2n5aMSsvEBdnDeFlYOtWxJA8", function (req, res) {
        res.type('text/plain').send("u5THNGTEOrqjVh_ImFL2n5aMSsvEBdnDeFlYOtWxJA8.4w15TVpvEySKY8ZLzTFjnFsM4AKdcZwl2yOxo4kUaqk");
    });
    router.get("/.well-known/acme-challenge/<second token>", function (req, res) {
        res.type('text/plain').send("<second data string>");
    });
    ```
    Save `routes.js`.

    Optional: test locally with `NODE_ENV=development node server.js` and `curl http://localhost:8080/.well-known/acme-challenge/<token>`.

5. In local shell, build & push the Docker image using `./blt.sh --build --push` (or the docker commands above on Windows).

6. On the prod server, pull & run using `./blt.sh --pull --run`.

    Test both URLs to confirm they have the correct data:

    ```
    curl -L http://blinkies.cafe/.well-known/acme-challenge/<first token>
    curl -L http://www.blinkies.cafe/.well-known/acme-challenge/<second token>
    ```

    (Port 80 redirects to https; Let's Encrypt follows the redirect, so that's fine as long as the current cert hasn't expired yet.)

7. In the local shell running `certbot`, press `Enter`. Certbot validates both challenges and saves the new certificate.

8. Copy `fullchain.pem` and `privkey.pem` from `/etc/letsencrypt/live/blinkies.cafe/` to the `certs/` directory in the repo root (`/app/certs/` inside the container). From WSL:

    ```
    sudo cp /etc/letsencrypt/live/blinkies.cafe/{fullchain,privkey}.pem /mnt/c/Users/amyfa/source/repos/blinkies.cafe/certs/
    ```

    Check the new cert:

    ```
    openssl x509 -in certs/fullchain.pem -noout -dates -ext subjectAltName
    ```

9. Delete the challenge routes from `routes.js` (`git status` should be clean afterwards).

10. In local shell, build & push Docker image again using `./blt.sh --build --push`.

    In prod shell, pull & run Docker image again using `./blt.sh --pull --run`.

11. Verify that the new certificate is being used:

    ```
    echo | openssl s_client -connect blinkies.cafe:443 -servername blinkies.cafe 2>/dev/null | openssl x509 -noout -dates
    ```

    Schedule next certificate renewal 1 month before expiry date.

## Renewal log
* 2026-10-18: renewed, expires 2027-01-16. Next renewal ~2026-12-16.

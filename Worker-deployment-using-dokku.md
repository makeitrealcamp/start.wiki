1. Setup dokku

 - Option 1: Digital ocean provides a droplet with dokku preinstalled
 - Option 2: DIY. Follow the instructions of http://progrium.viewdocs.io/dokku/

2. Add the ssh public key of the CI server to dokku. This has to be done in order to allow deployments from the CI server.
  
  ```
    $ dokku ssh-keys:add github github.pub
    #                           ^
    #                           path to public ssh key
  ```

3. Add the dokku remote so you can deploy with `git push`
 
  ```
    $ git remote add dokku-prod dokku@ip-of-server:start
    #                ^                             ^
    #                choose the name you want      App name
  ```

4. Create the app in the sever
  ```
    # Log in to the dokku server
    $ ssh root@ip-of-server
    $ dokku apps:create start
    #                   ^
    #                   Name of the app
  ```

5. Configurations for the evaluators that use docker

  ```
    # Log in to the dokku server
    $ ssh root@ip-of-server
    # Allow access to docker socket and docker binary
    $ chmod 777 /var/run/docker.sock
    $ chmod 777 /usr/bin/docker 
    # Create folder used by evaluators
    $ mkdir -p /app/tmp/ukku
    # Docker options to mount docker socket, docker binary and folder used by evaluators as volumes
    $ dokku docker-options:add start run,deploy "-v /var/run/docker.sock:/var/run/docker.sock -v /usr/bin/docker:/bin/docker -v /app/tmp/ukku:/app/tmp/ukku"
    # Add swap space 
    $ sudo fallocate -l 2048m /mnt/swap_file.swap
    $ sudo chmod 600 /mnt/swap_file.swap
    $ sudo mkswap /mnt/swap_file.swap
    $ sudo swapon /mnt/swap_file.swap
  ```

6. Setup ENV vars with `dokku config:add VAR=VAL`

7. Additionally setup the following ENV vars:
  ```
    $ ssh root@ip-of-server
    $ dokku config:add start SIDEKIQ_MONITOR=true \
      SIDEKIQ_MONITOR_USERNAME=the_username_you_want \
      SIDEKIQ_MONITOR_PASSWORD=some_secure_password \
      SIDEKIQ_CONCURRENCY=2 # The number of concurrent workers you want
  ```
8. Scale the worker
  ```
    $ ssh root@ip-of-server
    $ dokku ps:scale start worker=1
  ```

8. Deploy the application
  ```
    $ git push dokku-prod master
  ```

9. Check the sidekiq monitor web app

  ```
    $ ssh root@ip-of-server
    $ dokku urls start
  ```
  This command will show you an IP and a port. Copy and paste it and append `/sidekiq`.
  For example: `123.34.234.234:1324/sidekiq`. And use `SIDEKIQ_MONITOR_USERNAME` and    `SIDEKIQ_MONITOR_PASSWORD` to get access.


## Problems

Sometimes the docker socket is recreated and the file permission has to be reassigned by executing `chmod 777 /var/run/docker.sock`. Since it is an unpredictable behaviour that makes the evaluators crach, there's a cronjob that executes `chmod 777 /var/run/docker.sock` every minute. You can edit it by running `crontab -e`:

```
*/1 * * * * chmod 777 /var/run/docker.sock
```

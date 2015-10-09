1. Setup dokku

 - Option 1: Digital ocean provides a droplet with dokku preinstalled
 - Option 2: DIY. Follow the instructions of http://progrium.viewdocs.io/dokku/

2. Add the ssh public key of the CI server to dokku. This has to be done in order to allow deployments from the CI server.

3. Add the dokku remote so you can deploy with `git push`
 
  ```
    $ git remote add dokku-prod
    #                [choose the name you want]
  ```
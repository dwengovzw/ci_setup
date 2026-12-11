# ci_setup
Docker setup for continuous integration server for nodejs application

## Architecture

The setup has the following components (all running in their own docker container):
- (apache) An ***Apache** web server acting as a proxy to the external world. It is responsible for passing request to other containers.
- (apache_ssl) Same as the (apache) container but can be configured to use ssl with letsencrypt.
- (mongodb) A container running a ***mongodb** instance.
- (jenkins) A container running **jenkins**. This container is responsible for the CI/CD setup. It has a Jenkinsfile that is configured to download a nodejs source repository, build it, test it, and deploy it to the (blockly_development) container
- (blockly_development) A nodejs container for running the application.
- (blockly_staging) same as (blockly_development but for staging branch)


## Setup
- Install docker on your development machine accoring to the official instructions (https://docs.docker.com/engine/install/ubuntu/)
- To run docker without sudo add your user to the docker group
```bash
sudo groupadd docker
sudo usermod -aG docker ${USER}
```
login and logout for changes to take effect.
- Pull the CI/CD setup from github: 
```bash
mkdir deploy
git clone https://github.com/dwengovzw/ci_setup.git ./deploy
cd deploy
```
- install docker-compose:
```bash
sudo apt install docker-compose
```

- Create a folder *environments* and add the files *dev.env*, *stagign.env*, *test.env*, and *prod.env* with the correct configurations for your application. (you could also copy them from somwhere else ex. using scp)
  - The variables are listed in `backend/.env.example` in the app repository.
  - The files are read with Docker Compose (v2), which understands the same format as dotenv: quotes, values over several lines, `NAME =value`.

### How the app is built and deployed

- Jenkins checks out the app (`develop` for development, `unified` for staging and production) and runs `docker build` with the app repository's own `Dockerfile`. That build compiles the frontend and the backend and installs every compile toolchain.
- The image contains no `.env`. Development and staging start the container with `docker compose` and `jenkins/app.compose.yml`, which passes `/var/environments/<name>.env`. Production gets `prod.env` through `env_file:` in `docker-compose.production.yml`.
- Production: Jenkins pushes `tomneutens/blockly_production_server:latest` and `:sha-<commit>` to Docker Hub. On the production server, run `docker compose -f docker-compose.production.yml pull blockly_production && docker compose -f docker-compose.production.yml up -d blockly_production`. To roll back, set `image:` to a `:sha-<commit>` tag and run `up -d` again.
- The `blockly_development` image and the base images that `deploy.sh` builds are no longer used by the pipelines.
- Step-by-step production deploy, including the first switch to this setup and rollback: [PRODUCTION_DEPLOY.md](PRODUCTION_DEPLOY.md).

- Update the docker-compose.yml file to match your server hostname (secure web/web, volumes and environment)

### Get ssl certificates using Letsencrypt
- Change the server_name config in the /letsencrypt/docker-compose.yml file to match your server hostname.
- Navigate to the letsencrypt folder, build the image, and start the container:
```bash
cd letsencrypt
docker build -t lets-encrypt-apache . 
docker-compose up -d
```
- While the server is running, start the certbot docker container:
```bash
sudo docker run -it --rm \
-v /docker-volumes/etc/letsencrypt:/etc/letsencrypt \
-v /docker-volumes/var/lib/letsencrypt:/var/lib/letsencrypt \
-v $PWD/html:/data/letsencrypt \
-v /docker-volumes/var/log/letsencrypt:/var/log/letsencrypt \
certbot/certbot \
certonly --webroot \
--email [your_email] --agree-tos --no-eff-email \
--webroot-path=/data/letsencrypt \
-d [your_server_name] -d [your_server_alias]
```

f.e.:

sudo docker run -it --rm \
-v /docker-volumes/etc/letsencrypt:/etc/letsencrypt \
-v /docker-volumes/var/lib/letsencrypt:/var/lib/letsencrypt \
-v $PWD/html:/data/letsencrypt \
-v /docker-volumes/var/log/letsencrypt:/var/log/letsencrypt \
certbot/certbot \
certonly --webroot \
--email tom@dwengo.org --agree-tos --no-eff-email \
--webroot-path=/data/letsencrypt \
-d blockly-staging.dwengo.org


Add the following line to the crontab (*sudo crontab -e*):

0 23 * * * docker run --rm -it --name certbot -v "/docker-volumes/etc/letsencrypt:/etc/letsencrypt" -v "/docker-volumes/var/lib/letsencrypt:/var/lib/letsencrypt" -v "/docker-volumes/data/letsencrypt:/data/letsencrypt" -v "/docker-volumes/var/log/letsencrypt:/var/log/letsencrypt" certbot/certbot renew --webroot -w /data/letsencrypt --quiet && docker kill --signal=HUP apache_ssl

### Starting the production server
- Go to the apache_ssl folder.
- Update the server_name in the Dockerfile
- Open the httpd.conf file and update the proxy passes according to your needs. The default uses /development, /staging, and /jenkins for development, staging, and jenkins servers respectively. You could add other redirects (f.e. to the mongodb db.)
- Go back to the root of the repository and edit the docker-compose.yml file:
- Comment out the secure_web service and put the web service in comments.
- Update the server_name config under the environment settings.
- Update the volumes which contain the blockly-staging.dwengo.org part and repace it with your server name. (TODO: update this to be cleaner)
- Update the deploy.sh script by commenting out the line for the apache server and commenting in the line for the apache_ssl server.
- run 
```bash
sh deploy.sh
```
- If this hangs, see issues described below.

With this configuration, you should be able to access the $hostname/jenkins url from your browser. Navigate to this url and execute the steps below:

### Setting up a Jenkins build pipeline

- Update the /jenkins/Jenkinsfile.[build] to suit your CI/CD needs.
- Make sure you push these changes to this repo (you have forked).
- Access jenkins on [hostname]/jenkins. (or localhost:8081/jenkins when running locally)
- Create a new ***pipline** in jenkins and give it a logical name (ex. Development build).
- In the configuration menu under **Pipeline** select **Pipeline from SCM**.
- Add the referenct to this repo (f.e. https://github.com/dwengovzw/ci_setup.git).
- Set the branch to what you want (f.e. */main)
- Set script path to *jenkins/Jenkinsfile.[build]*
- Click Save


### Setting up a private docker registry for production deployment

-  Pull the default registry container:
```bash
docker run -d   -p 5001:5000   --restart=always   --name registry   registry:2
```
- Create a secure user
```bash
mkdir auth
username=THE_USERNAME_YOU_WANT_TO_SET
password=THE_PASSWORD_YOU_WANT_TO_SET
docker run --entrypoint htpasswd httpd:2 -Bbn $username $password > auth/htpasswd
```
- Stop the container
```bash
docker container stop registry
```

- Start the registry with authentication. If you do not run this registry behind a TLS encrypted proxy, make sure you configure TLS in the docker registry itself!
```bash
docker run -d \
  -p 5001:5000 \
  --restart=always \
  --name registry \
  -v "$(pwd)"/auth:/auth \
  -e "REGISTRY_AUTH=htpasswd" \
  -e "REGISTRY_AUTH_HTPASSWD_REALM=Registry Realm" \
  -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd \
  registry:2
```

- Push an image to the registry:
```bash
docker image tag $image_name:$tag localhost:5001/$username/$image_name:$tag
docker image push localhost:5001/$username/$image_name:$tag
```


### Issues with MTU
When running docker on a server wich uses virtualized network interfaces you might need to adjust the docker MTU so it is smaller or equal to the mtu of the host network interface. To find the mtu of the host and docker networks run *ip link*. To change the docker mtu add the following json to the /etc/docker/daemon.json file:

```json
{
  "mtu": 1454
}
```

[https://mlohr.com/docker-mtu/](https://mlohr.com/docker-mtu/)
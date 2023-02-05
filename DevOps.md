# Setup insecure registry on local docker

1. Go into the path on your local computer:
```bash
/etc/docker/daemon.json
```
2. Open deamon.json in text editor and setup content:
```bash
{
    "insecure-registries" : [ "hostname.cloudapp.net:5000" ]
}
```

3. Restart docker.
```bash
sudo systemctl restart docker
```

# [Blog docker, kuernetes](https://wkontenerach.pl/blog/)

# [Deploying an application on kubernetes from a to z](https://www.weave.works/blog/deploying-an-application-on-kubernetes-from-a-to-z)

## Docker

A instalação do Docker deve seguir o tutorial [digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04). Para iniciantes apenas aprenderem o jargão, ver [docker.com/docker-overview](https://docs.docker.com/engine/docker-overview).

Testes com `service docker status` e `sudo docker info`... A mensagem "WARNING swap zero" não é problema pois usamos SSD no servidor, ver [eaclarecimento sobre SWAP zero em SSD](https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04).

## Dovecot

Instalar com `docker pull tvial/docker-mailserver:latest`. Resulta em algo como
```
...
Digest: sha256:5479fa65cf......................................618889d
Status: Downloaded newer image for tvial/docker-mailserver:latest
```

Veja o resto, que parece ser plug-and-play... Ver https://github.com/tomav/docker-mailserver

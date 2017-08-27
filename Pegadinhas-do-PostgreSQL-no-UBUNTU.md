(texto transferido para https://github.com/UnB-CIDACS/observatorio-jats/blob/master/docs/instalacao_ubuntu16.md )

Apenas em caso de desespero use `sudo -u postgres psql`, e não irá funcionar em qualquer pasta ou pipe, é apenas para ter acesso ao `psql`.

## Padronização do acesso ao usuário *postgres*
O usuário *postgres* é padrão dentro das distribuições PostgreSQL, em todas as versões. É um usuário para testes, benchmarks e dados abertos, e pode ser bloqueado para conexões externas, mas é importante para o suporte e  manutenção, por exemplo via `ssh`.

Exceto por eventual erro de manipulação, o usuário *postgres* já existe tanto no Ubuntu (confira com `id -u postgres`) como dentro servidor postresql &mdash; certifique-se que o servidor está ativo com `service postgresql status`.

Na sequencia abaixo o `CREATE USER`  indicará erro mas é apenas sinal de que está em conformidade com os padrões. O `GRANT` reforça o uso da senha padrão.

```sh
sudo -u postgres psql  # aguarde feedback para senha, depois entre com o resto abaixo
CREATE USER postgres WITH PASSWORD 'postgres';
GRANT ALL PRIVILEGES ON DATABASE postgres to postgres;
\q
```

Para criar uma base qualquer é o mesmo `sudo -u postgres psql`  com `CREATE DATABASE novaBase;`.

Até aqui não temos ainda garantia de que os comandos padronizados de `psql`  utilizados em centenas de scripts e tutoriais irão funcionar... Falta garantir no UBUNTU que o usuário *postgres*  esteja nas configurações do shell.

### Configurando o shell

... Se no seu terminal (ou `ssh`), com usuário root (ou `suso su`), o comando `PGPASSWORD=postgres psql -U postgres` não funcionar automaticamente, sem pedir senha, é sinal precisa configurar.

https://stackoverflow.com/a/26735105/287948

(trust depois md5)

 


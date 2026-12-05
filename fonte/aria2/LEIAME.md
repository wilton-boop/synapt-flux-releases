# Código-fonte do aria2 distribuído com o Synapt Flux (GPL-2.0)

O `bin\aria2c.exe` do Synapt Flux é o aria2 **1.37.0 oficial** (https://github.com/aria2/aria2,
tag `release-1.37.0`) com **uma única alteração**: o teto de conexões por servidor passa de 16 para 64
(`conexoes-64.patch`).

Para recompilar exatamente o mesmo executável (precisa de Docker):

```
docker build -t synapt-aria2 .          (nesta pasta: Dockerfile + conexoes-64.patch)
docker create --name a synapt-aria2 && docker cp a:/aria2/src/aria2c.exe . && docker rm a
```

O Dockerfile baixa o código oficial do aria2 e das bibliotecas (gmp, expat, sqlite, zlib, c-ares,
libssh2) das fontes oficiais e aplica o patch. Licença do aria2: GPL-2.0 com exceção para OpenSSL
(https://github.com/aria2/aria2/blob/master/COPYING).
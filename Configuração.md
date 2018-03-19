Algumas edições da VM necessitam de algumas correções para o funcionamento pleno. Para isso, basta rodar o comando abaixo:

```wget -O - https://gist.githubusercontent.com/jeffersonsouza/14e1ac073673f7c643df0355672d8d0a/raw/47ea3f7d23248db0852bc9ef391b4bc58898d22a/fix-vm.sh | bash```

```docker pull jeffersonsouza/jenkins:alpine```
```docker pull jeffersonsouza/jenkins:slave-php5```

Para efetuar o login no Docker Hub, basta executar o seguinte comando no terminal:

```$ docker login```

Será solicitado o seu login e senha, cadastrados previamente no Docker Hub, basta informa-los.

Assim que for feito os dois passos da autenticação, caso tenha sido feita com sucesso, você poderá ver o token gerado para a sua sessão no seguinte caminho.

```$ cat ~/.docker/config.json```

Caso você esteja tentando fazer o seu login em um Registry Privado, você precisará informar a URL do Registry também, como no exemplo abaixo:

```$ docker login registry.meusite.com.br```

Será solicitado o seu usuário e senha, assim como no primeiro exemplo, e as informações de autenticação estarão disponíveis no mesmo local, no arquivo ```~/.docker/config.json```.
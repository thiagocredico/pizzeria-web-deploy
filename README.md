# Pizzaria Forno da Vila — Meu Negócio na Nuvem

Projeto desenvolvido para o **Projeto 1: Meu Negócio na Nuvem**, simulando a
publicação do site institucional de uma pizzaria com Docker, Nginx como proxy
reverso, domínio local e CI com GitHub Actions.

A **Forno da Vila** é um negócio fictício. O site apresenta a pizzaria, alguns
itens do cardápio, horário e endereço de exemplo. O objetivo é demonstrar a
arquitetura de publicação local; não há backend de pedidos nem domínio público
registrado.

## Sumário

- [Tecnologias](#tecnologias)
- [Ferramentas utilizadas](#ferramentas-utilizadas)
- [Arquitetura proposta](#arquitetura-proposta)
- [Execução do projeto](#execução-do-projeto)
- [01 - Configurando o domínio local](#01---configurando-o-domínio-local)
- [02 - Build e execução com Docker Compose](#02---build-e-execução-com-docker-compose)
- [Acessando a aplicação](#acessando-a-aplicação)
- [Nginx e proxy reverso](#nginx-e-proxy-reverso)
- [Roteiro de apresentação técnica](#roteiro-de-apresentação-técnica)
- [CI/CD com GitHub Actions](#cicd-com-github-actions)
- [Evidência do funcionamento](#evidência-do-funcionamento)
- [Solução de problemas](#solução-de-problemas)
- [Validação e estado da entrega](#validação-e-estado-da-entrega)
- [Autor](#autor)

## Tecnologias

- **HTML5 e CSS3** — página estática, responsiva e sem dependências de frontend.
- **Nginx** — servidor web da aplicação e proxy reverso de entrada.
- **Docker** — empacotamento do site em uma imagem.
- **Docker Compose** — execução dos contêineres e criação da rede privada.
- **GitHub Actions** — validação do Compose, build e smoke test em push e pull request.
- **Arquivo `hosts`** — resolução local de `pizzaria.test`, sem configuração de DNS público.

## Ferramentas utilizadas

- **VS Code**
- **Git**
- **Docker Desktop com Docker Compose v2**
- **Navegador web**

Não é necessário instalar Node.js, Java, Maven ou dependências de frontend.

## Arquitetura proposta

A solução tem dois contêineres na mesma rede bridge criada pelo Compose:

- **`proxy`** — usa a imagem oficial Nginx com digest fixo, publica a porta 80
  do host e encaminha as requisições para o serviço `site`.
- **`site`** — imagem construída pelo [Dockerfile](Dockerfile), também baseada
  no mesmo digest Nginx; serve os arquivos estáticos de `site/` na porta 80
  interna.

```mermaid
flowchart LR
    DEV["Desenvolvedor"] -->|"git push / pull request"| GH["GitHub"]
    GH --> GHA["GitHub Actions"]
    GHA --> CONFIG["Valida docker-compose.yml"]
    CONFIG --> BUILD["Constrói a imagem do serviço site"]
    BUILD --> SMOKE["Sobe serviços, testa HTTP e Nginx"]

    BROWSER["Navegador"] -->|"http://pizzaria.test"| HOSTS["hosts local<br/>127.0.0.1"]
    HOSTS -->|"porta 80 do host"| PROXY["Nginx<br/>contêiner proxy"]
    PROXY -->|"HTTP / DNS interno do Compose"| SITE["Nginx<br/>contêiner site"]
    SITE --> HTML["HTML, CSS e favicon"]
```

### Fluxo de acesso

1. O navegador resolve `pizzaria.test` para `127.0.0.1` usando o arquivo
   `hosts` da máquina.
2. A porta 80 publicada pelo Compose entrega a requisição ao contêiner `proxy`.
3. O Nginx encaminha a requisição para `http://site:80` pela rede privada do
   Compose, usando o nome do serviço `site` como DNS interno.
4. O Nginx do serviço `site` devolve a página estática ao navegador.

Somente o contêiner `proxy` publica uma porta no host; o serviço `site` fica
acessível apenas dentro da rede Docker.

### Arquivos principais

| Arquivo | Responsabilidade |
|---|---|
| [Dockerfile](Dockerfile) | Cria a imagem do site e copia os arquivos estáticos para o Nginx. |
| [.dockerignore](.dockerignore) | Mantém no contexto de build somente os arquivos do site. |
| [docker-compose.yml](docker-compose.yml) | Orquestra os serviços `proxy` e `site` e sua rede. |
| [nginx/default.conf](nginx/default.conf) | Define o Nginx de entrada e o `proxy_pass` para `site:80`. |
| [site/index.html](site/index.html) | Conteúdo e estilos responsivos do site institucional. |
| [site/favicon.svg](site/favicon.svg) | Ícone do site. |
| [APRESENTACAO.md](APRESENTACAO.md) | Roteiro de apresentação com exemplos e decisões técnicas. |
| [.github/workflows/build-site.yml](.github/workflows/build-site.yml) | Valida o Compose, constrói a imagem e testa HTTP/Nginx no GitHub Actions. |

## Execução do projeto

### Requisitos

- Docker Desktop instalado e iniciado, com Docker Compose v2 disponível.
- Git, caso o projeto ainda não esteja clonado.
- Porta 80 disponível no computador, ou uma alteração de porta conforme a
  seção [Solução de problemas](#solução-de-problemas).

### 01 - Configurando o domínio local

O nome `pizzaria.test` é usado apenas nesta máquina e não exige compra de
domínio nem configuração de DNS público.

Adicione a linha abaixo ao arquivo `hosts` com privilégios de administrador:

```text
127.0.0.1 pizzaria.test
```

Localização do arquivo:

- **Windows:** `C:\Windows\System32\drivers\etc\hosts`
- **Linux e macOS:** `/etc/hosts`

O provedor escolhido como referência para um futuro domínio `.com.br` é o
**Registro.br**. Nenhum domínio é comprado ou apontado neste projeto; o sufixo
`.test` é reservado para testes e a configuração local só funciona nas máquinas
que tiverem essa entrada no `hosts`.

### 02 - Build e execução com Docker Compose

Na raiz do repositório, valide a configuração e construa/inicie os serviços:

```sh
docker compose config -q
docker compose up --build -d
```

O Compose constrói a imagem `site` a partir do [Dockerfile](Dockerfile) e usa a
mesma imagem Nginx, fixada por digest, no proxy. Os healthchecks verificam o
servidor web e o proxy aguarda o serviço `site` ficar saudável. Para conferir
o estado:

```sh
docker compose ps
```

Para acompanhar os logs:

```sh
docker compose logs -f proxy site
```

Para validar a configuração do Nginx dentro dos contêineres:

```sh
docker compose exec -T proxy nginx -t
docker compose exec -T site nginx -t
```

Para parar e remover os contêineres e a rede criada pelo Compose:

```sh
docker compose down
```

## Acessando a aplicação

Com os serviços ativos, abra qualquer um destes endereços:

- [http://localhost](http://localhost) — funciona sem editar o arquivo `hosts`.
- [http://pizzaria.test](http://pizzaria.test) — funciona após configurar o
  `hosts`.

| Serviço | Porta no contêiner | Porta publicada no host |
|---|---:|---:|
| `proxy` — Nginx de entrada | 80 | 80 |
| `site` — Nginx do site | 80 | Não publicada |

O site contém apresentação da pizzaria, cardápio ilustrativo, horário e
endereço fictício. Ele não processa pedidos nem acessa serviços externos.

## Nginx e proxy reverso

A configuração em [nginx/default.conf](nginx/default.conf) atende os nomes
`pizzaria.test` e `localhost`. Para cada requisição, encaminha o tráfego a
`http://site:80` e preserva os cabeçalhos `Host`, `X-Real-IP`,
`X-Forwarded-For` e `X-Forwarded-Proto`.

A configuração é montada no contêiner `proxy` como somente leitura. O Nginx do
serviço `site` serve os arquivos copiados para `/usr/share/nginx/html/` durante
o build da imagem.

## Roteiro de apresentação técnica

O [APRESENTACAO.md](APRESENTACAO.md) traz um roteiro de demonstração, exemplos
de comandos, perguntas prováveis e justificativas das decisões de arquitetura.

## Justificativas das decisões

- **Nginx em vez de Apache:** o conteúdo é estático e não precisa de runtime de
  aplicação. O Nginx serve os arquivos com pouca configuração e também atende
  ao requisito de proxy reverso, sem adicionar uma stack de backend.
- **Proxy e site em contêineres separados:** a separação deixa explícito o fluxo
  de entrada e mantém o serviço web fora das portas publicadas no host. O proxy
  recebe as requisições e encaminha ao serviço `site` pela rede interna do
  Compose. Para um site pequeno, seria possível servir tudo em um contêiner; a
  divisão foi escolhida para demonstrar a arquitetura solicitada.
- **`hosts` e domínio `.test`:** permitem testar um nome local sem comprar um
  domínio nem alterar DNS público. `.test` é reservado para testes e não deve
  ser usado como domínio de produção. O Registro.br foi escolhido somente como
  referência para um futuro domínio brasileiro `.com.br`.
- **GitHub Actions:** integra o build ao repositório, executando em push e pull
  request. O workflow valida a configuração, constrói a imagem, sobe os
  contêineres temporariamente e testa a resposta HTTP e o Nginx. Ele não publica
  em registry nem implanta em produção porque o objetivo é uma simulação local.

## CI/CD com GitHub Actions

O workflow
[.github/workflows/build-site.yml](.github/workflows/build-site.yml) é iniciado
em `push`, pull request ou manualmente (`workflow_dispatch`). Ele:

1. Faz checkout do repositório.
2. Valida o Compose com `docker compose config -q`.
3. Constrói a imagem do site com `docker compose build site`.
4. Sobe temporariamente os serviços e faz uma requisição HTTP simulando o host
   `pizzaria.test`; confirma o conteúdo esperado e executa `nginx -t` nos dois
   contêineres.
5. Remove os contêineres ao final, inclusive quando uma verificação falha.

O workflow tem permissão `contents: read`. Ele não publica a imagem em um
registry nem implanta o site em produção; a execução local usa
`docker compose up --build -d`.

## Evidência do funcionamento

O site foi aberto e validado em `http://pizzaria.test`. A captura do navegador,
com o endereço visível, está salva em
[`docs/evidencias/pizzaria-local.png`](docs/evidencias/pizzaria-local.png):

![Captura do site Forno da Vila funcionando em pizzaria.test](docs/evidencias/pizzaria-local.png)

## Solução de problemas

### A porta 80 já está ocupada

Altere o mapeamento do serviço `proxy` em [docker-compose.yml](docker-compose.yml):

```yaml
ports:
  - "8080:80"
```

Recrie os serviços com `docker compose up --build -d` e acesse
`http://localhost:8080` ou `http://pizzaria.test:8080`. A porta 80 interna dos
contêineres e o proxy reverso não precisam ser alterados.

### O domínio local não abre

- Confira se a linha `127.0.0.1 pizzaria.test` foi salva no arquivo `hosts`.
- Confirme que o Docker está em execução com `docker compose ps`.
- Teste primeiro `http://localhost` para separar problemas do site de problemas
  de resolução do nome local.
- Se a porta do proxy foi alterada para 8080, inclua `:8080` no endereço.

### O Docker não conecta ao engine

Inicie o Docker Desktop e aguarde o engine ficar pronto. Depois, tente novamente
`docker compose config -q` e `docker compose up --build -d`.

## Validação e estado da entrega

- **Diagrama da arquitetura:** incluído neste README, com os fluxos de acesso e CI.
- **Dockerfile e Compose:** incluídos e validados localmente.
- **Contexto de build:** [.dockerignore](.dockerignore) inclui somente `site/`,
  reduzindo o conteúdo enviado ao Docker.
- **Nginx/proxy reverso:** configurado entre `proxy` e `site`; ambos os arquivos
  de configuração passaram em `nginx -t`.
- **CI:** workflow validou o Compose, construiu a imagem, testou HTTP e validou
  os dois Nginx no runner remoto do
  [GitHub Actions](https://github.com/thiagocredico/pizzeria-web-deploy/actions/runs/46321083286).
- **Domínio local:** documentado para `pizzaria.test`; o arquivo `hosts` do
  computador não é alterado automaticamente.
- **Funcionamento:** imagem construída e site conferido em
  `http://pizzaria.test`; a captura está incluída acima.

O workflow do GitHub Actions foi executado com sucesso no commit
`a6969cdf3bb4596e8acfe3ab47b9efc51126842a`, no branch `main`.

## Autor

### Thiago Banfi Credico

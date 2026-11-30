# Roteiro de explicação técnica — Apresentação

Este roteiro ajuda a apresentar a arquitetura da **Pizzaria Forno da Vila** e
explica as decisões técnicas no formato pergunta provável → resposta. Os
arquivos indicados podem ser abertos durante a demonstração.

## 1. Visão geral em uma frase

Um site institucional estático é servido por Nginx em Docker; um segundo Nginx
atua como proxy reverso, o domínio local `pizzaria.test` aponta para a máquina
via `hosts`, e o GitHub Actions valida a configuração e testa a imagem.

## 2. Como uma visita chega ao site?

**Pergunta provável:** “O que acontece quando alguém abre `pizzaria.test`?”

**Resposta:** O navegador consulta o arquivo `hosts` e resolve o nome para
`127.0.0.1`. A porta 80 do computador encaminha a requisição ao contêiner
`proxy`. Esse Nginx preserva os cabeçalhos da requisição e usa o DNS interno do
Compose para encaminhá-la a `http://site:80`. O Nginx do serviço `site` devolve
os arquivos HTML e CSS.

```text
Navegador
  -> pizzaria.test / 127.0.0.1
  -> porta 80 do host
  -> contêiner proxy
  -> http://site:80 na rede Docker
  -> página estática
```

O fluxo está representado no diagrama Mermaid do [README.md](README.md).

## 3. Por que HTML/CSS estático em vez de uma aplicação com backend?

**Pergunta provável:** “Por que não há API, banco de dados ou servidor de
aplicação?”

**Resposta:** O objetivo é simular a publicação de um site institucional. A
página apresenta o negócio, o cardápio ilustrativo, o horário e um endereço
fictício; ela não recebe pedidos nem precisa armazenar dados. Servir arquivos
estáticos atende ao escopo com menos componentes e torna o build simples. Um
sistema de pedidos real exigiria backend, validação, persistência e cuidados
adicionais que não fazem parte deste projeto.

## 4. Por que Nginx em vez de Apache?

**Pergunta provável:** “Por que escolheram Nginx?”

**Resposta:** O Nginx consegue servir os arquivos estáticos e também funcionar
como proxy reverso. Assim, ele cobre os dois papéis exigidos pelo projeto sem
adicionar um runtime de aplicação. A imagem oficial é pequena e o arquivo de
configuração do proxy deixa explícito o encaminhamento para o serviço `site`.

Veja [Dockerfile](Dockerfile) e [nginx/default.conf](nginx/default.conf).

## 5. Por que separar `proxy` e `site` em dois contêineres?

**Pergunta provável:** “Não seria mais simples colocar tudo em um único
contêiner?”

**Resposta:** Seria possível para um site pequeno, mas a separação demonstra
claramente o papel de cada componente: `proxy` é o único serviço exposto no
host; `site` serve o conteúdo dentro da rede privada do Compose. Isso também
permite alterar a configuração de entrada sem misturá-la aos arquivos do site.
O `proxy` aguarda o healthcheck do `site` antes de iniciar.

Veja os serviços e a rede em [docker-compose.yml](docker-compose.yml).

## 6. Por que `pizzaria.test` e o arquivo `hosts`?

**Pergunta provável:** “Esse domínio está registrado na internet?”

**Resposta:** Não. A entrada `127.0.0.1 pizzaria.test` no arquivo `hosts` faz o
nome funcionar apenas na máquina configurada, sem compra de domínio nem
alteração de DNS público. O sufixo `.test` é reservado para testes. O
Registro.br foi escolhido somente como referência para um possível domínio
`.com.br` no futuro; o projeto não registra nem publica um domínio real.

Para a demonstração, a linha deve existir no arquivo `hosts` da máquina:

```text
127.0.0.1 pizzaria.test
```

## 7. Por que usar GitHub Actions se a demonstração é local?

**Pergunta provável:** “O workflow publica o site na internet?”

**Resposta:** Não. O GitHub Actions automatiza verificações de CI, mas não
implanta em produção. Em `push`, pull request ou execução manual, o workflow
valida o Compose, constrói a imagem, inicia os serviços, testa uma requisição
HTTP com o host `pizzaria.test`, verifica a configuração dos dois Nginx e remove
os contêineres ao final. A publicação em registry e o deploy foram deixados de
fora para manter o projeto dentro do escopo de simulação local.

O workflow está em
[.github/workflows/build-site.yml](.github/workflows/build-site.yml). A execução
no runner remoto foi concluída com sucesso no
[GitHub Actions](https://github.com/thiagocredico/pizzeria-web-deploy/actions/runs/46321083286).

## 8. Por que fixar a imagem, usar healthchecks e limitar o contexto?

**Pergunta provável:** “O que foi feito para tornar a execução mais previsível?”

**Resposta:** O Dockerfile e o serviço `proxy` usam o mesmo digest da imagem
Nginx. Isso evita que builds diferentes passem a usar silenciosamente uma
imagem alterada sob a mesma tag; a atualização do digest deve ser deliberada.
Os healthchecks verificam se os servidores respondem, e o Compose só inicia o
proxy depois que o serviço `site` fica saudável. O
[.dockerignore](.dockerignore) limita o contexto de build aos arquivos em
`site/`, evitando enviar arquivos sem relação com a imagem.

## 9. Como executar uma demonstração ao vivo?

Na raiz do repositório, com o Docker Desktop iniciado:

```sh
docker compose config -q
docker compose up --build -d
docker compose ps
```

Abra `http://pizzaria.test` no navegador. Para demonstrar o encaminhamento
mesmo sem depender da resolução local, também é possível testar o cabeçalho
`Host` diretamente:

```sh
curl.exe -i -H "Host: pizzaria.test" http://127.0.0.1/
```

O resultado esperado é HTTP `200` e o HTML da página Forno da Vila. Para
mostrar a configuração do servidor:

```sh
docker compose exec -T proxy nginx -t
docker compose exec -T site nginx -t
```

Ao terminar, remova os serviços:

```sh
docker compose down
```

## 10. Quais são os limites conhecidos?

- O conteúdo e o endereço são fictícios e o site não recebe pedidos.
- `pizzaria.test` só funciona em máquinas com a entrada correspondente no
  arquivo `hosts`; não é um domínio público.
- O workflow verifica build e funcionamento, mas não publica imagem nem faz
  deploy.
- A execução remota do workflow foi confirmada; o deploy público continua fora
  do escopo.

## 11. Arquivos para abrir durante a apresentação

| Assunto | Arquivo |
|---|---|
| Arquitetura e fluxo de acesso | [README.md](README.md) |
| Imagem do site e digest Nginx | [Dockerfile](Dockerfile) |
| Serviços, portas, rede e healthchecks | [docker-compose.yml](docker-compose.yml) |
| Proxy reverso e cabeçalhos | [nginx/default.conf](nginx/default.conf) |
| Página institucional | [site/index.html](site/index.html) |
| Build e smoke test automatizados | [.github/workflows/build-site.yml](.github/workflows/build-site.yml) |
| Evidência local | [docs/evidencias/pizzaria-local.png](docs/evidencias/pizzaria-local.png) |

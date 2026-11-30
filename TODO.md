# TODO — Projeto 1: Meu Negócio na Nuvem

Este arquivo registra o escopo, os critérios de aceite e o andamento da entrega
da Pizzaria Forno da Vila. Uma tarefa só é marcada como concluída após validação
observável; configurações locais e execuções remotas são registradas
separadamente.

## 0. Escopo e decisões

- [x] Definir o negócio como a pizzaria fictícia **Forno da Vila**.
- [x] Manter o site institucional estático, sem backend de pedidos ou banco de dados.
- [x] Usar HTML/CSS e Nginx em Docker para servir o conteúdo.
- [x] Separar o Nginx de entrada (`proxy`) do Nginx do site (`site`).
- [x] Usar GitHub Actions para validar o Compose e construir a imagem do site.
- [x] Simular o domínio local `pizzaria.test` pelo arquivo `hosts`.
- [x] Restringir o contexto Docker aos arquivos do site com `.dockerignore`.
- [x] Ignorar o arquivo local `Projeto2.md`, que é referência de avaliação e não
  um artefato do projeto.
- [x] Usar o Registro.br apenas como provedor de referência para um futuro domínio
  `.com.br`; não comprar nem registrar um domínio real.

### Decisões registradas

- Apenas o contêiner `proxy` publica uma porta no host; `site` fica na rede
  privada do Compose.
- O proxy resolve `site` pelo DNS interno da rede Docker e encaminha as
  requisições para `http://site:80`.
- O workflow constrói a imagem localmente no runner, sem publicar em registry
  nem implantar em produção.
- O sufixo `.test` representa apenas o ambiente de demonstração local.
- As imagens Nginx usam o mesmo digest fixo para que o site e o proxy usem uma
  versão reproduzível.

**Aceite:** escopo consistente com o Projeto 1 e decisões documentadas no
[README.md](README.md).

## 1. Site institucional

- [x] Criar a página da pizzaria com apresentação, cardápio, horário e endereço
  fictício.
- [x] Incluir navegação por seções, favicon e layout responsivo.
- [x] Servir os arquivos estáticos pelo Nginx do serviço `site`.

**Aceite:** página abre no navegador, exibe o conteúdo principal e os itens do
cardápio; validado em `http://pizzaria.test`.

## 2. Docker e Docker Compose

- [x] Criar um [Dockerfile](Dockerfile) baseado em `nginx:alpine` que copia o
  site para a imagem.
- [x] Fixar o digest da imagem Nginx no Dockerfile e no proxy do Compose.
- [x] Criar [.dockerignore](.dockerignore) para enviar somente `site/` no
  contexto de build.
- [x] Definir os serviços `site` e `proxy` e a rede bridge em
  [docker-compose.yml](docker-compose.yml).
- [x] Publicar somente a porta 80 do proxy no host.
- [x] Adicionar healthchecks e fazer o proxy aguardar o serviço `site` saudável.
- [x] Validar a configuração com `docker compose config -q`.
- [x] Construir as imagens e iniciar os serviços com
  `docker compose up --build -d`.
- [x] Verificar o estado dos contêineres com `docker compose ps`.

**Aceite:** Compose válido, imagem do site construída, contêineres em execução e
site respondendo por meio do proxy.

## 3. Nginx como proxy reverso

- [x] Configurar `server_name` para `pizzaria.test` e `localhost`.
- [x] Encaminhar as requisições para `http://site:80`.
- [x] Preservar os cabeçalhos `Host`, `X-Real-IP`, `X-Forwarded-For` e
  `X-Forwarded-Proto`.
- [x] Montar a configuração do proxy como somente leitura.
- [x] Validar ambos os Nginx com `docker compose exec -T <serviço> nginx -t`.

**Aceite:** ambos os testes `nginx -t` passam; uma requisição HTTP pelo proxy
retorna o site esperado.

## 4. Simulação de domínio

- [x] Adicionar `127.0.0.1 pizzaria.test` ao arquivo `hosts` do Windows.
- [x] Confirmar que `pizzaria.test` resolve para `127.0.0.1`.
- [x] Abrir `http://pizzaria.test` e confirmar resposta HTTP 200 com o conteúdo
  da pizzaria.
- [x] Documentar no README a localização do arquivo `hosts`, o Registro.br como
  referência e a ausência de registro DNS público.

**Aceite:** o nome local resolve e o navegador acessa a aplicação pelo domínio
simulado.

## 5. CI com GitHub Actions

- [x] Criar o workflow
  [.github/workflows/build-site.yml](.github/workflows/build-site.yml) para
  `push`, pull request e execução manual.
- [x] Restringir a permissão do workflow a `contents: read`.
- [x] Incluir validação do Compose e build da imagem do serviço `site`.
- [x] Adicionar smoke test HTTP com `Host: pizzaria.test`, validação `nginx -t`
  nos dois serviços e limpeza dos contêineres via `trap`.
- [x] Confirmar localmente build, HTTP com host header, healthchecks e ambos os
  testes `nginx -t`.
- [x] Publicar o workflow no GitHub e confirmar uma execução bem-sucedida no
  [runner remoto](https://github.com/thiagocredico/pizzeria-web-deploy/actions/runs/46321083286).

**Aceite final:** o workflow aparece no repositório remoto e uma execução termina
com sucesso no commit `a6969cdf3bb4596e8acfe3ab47b9efc51126842a`.

## 6. Evidência do funcionamento

- [x] Abrir a página pelo domínio `http://pizzaria.test`.
- [x] Salvar uma captura do navegador com `http://pizzaria.test` visível em
  [docs/evidencias/pizzaria-local.png](docs/evidencias/pizzaria-local.png).
- [x] Incorporar a captura à seção de evidências do [README.md](README.md).

**Aceite:** o arquivo de imagem existe no projeto e mostra a página institucional
carregada pelo domínio local, com o endereço visível na barra do navegador.

## 7. Justificativas e apresentação

- [x] Documentar o cenário, o diagrama, a topologia dos contêineres, os comandos
  de execução, o domínio local e o workflow no README.
- [x] Explicar no README a escolha do Nginx, a separação dos serviços, o uso de
  `hosts`/`.test` e os limites do workflow sem deploy de produção.
- [x] Criar [APRESENTACAO.md](APRESENTACAO.md) com roteiro ao vivo, exemplos de
  comandos e respostas para perguntas prováveis sobre as decisões técnicas.

**Aceite:** decisões de servidor, topologia, domínio e CI/CD estão justificadas
em relação aos objetivos e limites do projeto.

## 8. Checklist dos itens obrigatórios

| Item do enunciado | Estado | Evidência |
|---|---|---|
| Diagrama: servidor, aplicação, domínio e CI | [x] | Diagrama Mermaid no [README.md](README.md). |
| Dockerfile | [x] | [Dockerfile](Dockerfile), digest fixo e build local concluído. |
| `docker-compose.yml` | [x] | [docker-compose.yml](docker-compose.yml), configuração e healthchecks validados. |
| Nginx/proxy reverso | [x] | [nginx/default.conf](nginx/default.conf), `nginx -t` passou. |
| CI/CD | [x] | [Workflow](.github/workflows/build-site.yml); [execução remota concluída com sucesso](https://github.com/thiagocredico/pizzeria-web-deploy/actions/runs/46321083286). |
| Domínio simulado | [x] | `hosts` configurado; resolução e acesso HTTP confirmados. |
| Print do site | [x] | [Captura da aplicação](docs/evidencias/pizzaria-local.png). |

## 9. Critérios de avaliação

| Critério | Peso | Aceite para nível avançado | Estado |
|---|---:|---|---|
| Clareza e funcionalidade | 20% | Diagrama diferencia o fluxo web do fluxo CI; acesso local pelo domínio e pelo proxy foi validado. | [x] |
| Uso correto do Docker | 20% | Imagem reproduzível; Compose usa rede privada, healthchecks e publica apenas o proxy. | [x] |
| Configuração do servidor | 20% | Nginx recebe a requisição, encaminha para `site:80` e passa na validação de configuração. | [x] |
| CI/CD | 20% | Workflow validou Compose, construiu a imagem, testou HTTP/Nginx e limpou os serviços; execução remota concluída com sucesso. | [x] |
| Apresentação e justificativas | 20% | README explica cenário, decisões, execução e evidência com justificativas explícitas. | [x] |

## Registro de andamento

- **Docker local:** `docker compose config -q`, build sem cache, healthchecks e
  subida dos contêineres concluídos; o endpoint local retornou HTTP 200.
- **Contexto Docker:** após adicionar `.dockerignore`, o build envia somente os
  arquivos necessários de `site/`; `Projeto2.md` permanece fora do contexto e do
  versionamento.
- **Nginx:** `nginx -t` passou nos serviços `proxy` e `site`.
- **Domínio:** `pizzaria.test` resolveu para `127.0.0.1` e serviu o site com
  HTTP 200.
- **Evidência:** captura salva em `docs/evidencias/pizzaria-local.png` e
  referenciada no README.
- **GitHub Actions remoto:** execução
  [concluída com sucesso](https://github.com/thiagocredico/pizzeria-web-deploy/actions/runs/46321083286)
  no commit `a6969cdf3bb4596e8acfe3ab47b9efc51126842a`.
- **Publicação:** commit enviado ao branch `main`; `Projeto2.md` permaneceu
  ignorado e fora do commit.
- **Pendências:** nenhum item obrigatório da rubrica permanece pendente.

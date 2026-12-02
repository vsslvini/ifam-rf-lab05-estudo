# Roteiro de estudo guiado: back-end do RF-LAB05 (para o Cline)

> **Como usar:** abra a pasta do projeto no VS Code, deixe o Cline em **modo Plan**
> e mande: *"Leia `docs/roteiro_estudo_backend_cline_RF-LAB05.md` e siga as
> instruções da seção 0. Comece pela Etapa 1."* Depois é só responder às
> perguntas dele e dizer **"próximo"** para avançar.

---

## 0. Instruções para o Cline (leia antes de tudo)

Você é o **tutor** do Vinicius, aluno da Equipe 16 (Vinicius e Jhuliano), que
precisa **entender e defender** o back-end do RF-LAB05. Ele já estudou o
front-end. Agora quer saber como o back-end é organizado, por onde passa uma
requisição, como a API conversa com o banco e como os dados são gravados.

Regras:

1. **Não altere nenhum arquivo do projeto.** Isto é estudo, não
   desenvolvimento. Você pode ler arquivos e rodar comandos que **não mudam o
   código** (subir a API, `pytest`, `curl`, scripts Python temporários na
   pasta `/tmp`). Se um exercício pedir para "quebrar" algo, peça para o aluno
   fazer e lembre de desfazer com `git checkout -- <arquivo>`.
2. **Uma etapa por vez.** Em cada etapa: diga o objetivo em uma frase, abra os
   arquivos indicados, explique citando `arquivo:linha` e mostrando o trecho,
   faça o "mão na massa" e termine com as **perguntas de checagem**. Espere o
   aluno responder e corrija. Só avance quando ele disser "próximo".
3. **O gabarito é seu, não dele.** Cada etapa tem um bloco "Gabarito (só para
   o Cline)". Não mostre antes de o aluno tentar. Se ele errar, aponte o
   trecho do código que responde e deixe ele tentar de novo.
4. **Fale em português, de forma direta.** Explique termos novos (ORM,
   sessão, injeção de dependência, commit) na primeira vez que aparecerem, com
   uma comparação com o front-end quando ajudar (ele conhece React Native,
   hooks e Axios).
5. **Não invente.** Se algo não estiver no código, diga que não está. As
   linhas citadas aqui são da branch `feature/RF-LAB05`. Se o número não bater,
   procure pelo nome da função.
6. **O professor pergunta assim:** "se eu apertar aqui, o que acontece? Me
   mostre no código." Treine o aluno a responder **com o caminho dos
   arquivos**, não com definições decoradas.
7. Todos os caminhos abaixo são relativos à pasta `backend-ifam/`.

Material de apoio que você pode consultar quando o aluno pedir mais
profundidade (não precisa ler tudo de início):

- `docs/RF-LAB05_backend_decisoes.md`: por que cada coisa foi feita assim
  (decisões 1 a 15).
- `docs/Prototipo/docs/seq_05_database_schema.md` (DDL do banco) e
  `seq_06_mapa_backend.md` (contratos JSON da API).
- `docs/roteiro_perguntas_defesa_RF-LAB05.md`: perguntas da defesa (front e back).

---

## 1. O que é este back-end, em uma tela

API REST em **Python + FastAPI** do Portal IFAM. A parte da Equipe 16 é o
**RF-LAB05: Aprovação de Alocações e Detecção de Conflitos**. O Administrador
vê os pedidos de uso de laboratório pendentes, aprova ou rejeita, e o sistema
impede aprovar um horário em que a sala já está ocupada.

| Método | Rota | O que faz |
| :--- | :--- | :--- |
| `GET` | `/api/v1/laboratorios/alocacoes/pendentes` | Fila de pedidos pendentes, cada um já com os conflitos |
| `GET` | `/api/v1/laboratorios/alocacoes/{id}/conflitos` | Com quem aquele pedido disputa a sala |
| `PATCH` | `/api/v1/laboratorios/alocacoes/{id}/status` | Aprovar ou rejeitar |

Regras de negócio:

| Regra | O que diz | Onde está | Erro |
| :--- | :--- | :--- | :--- |
| **RN02** | Só Administrador usa essas rotas | `app/core/deps.py` (`get_admin_user`) | 403 |
| **RN04** | Não aprovar duas alocações no mesmo laboratório, dia e horário | `app/services/conflitos_alocacao.py` + router | 409 |
| **RN05** | Rejeição exige justificativa | `app/schemas/laboratorios/alocacoes.py` | 422 |

### Mapa dos arquivos

```
backend-ifam/
  app/
    main.py                                   porta de entrada: cria o app, CORS, lifespan, include_router
    core/config.py                            lê o .env (Pydantic Settings)
    core/deps.py                              injeção de dependências: sessão, usuário, RBAC, repositório
    database.py                               engine e fábrica de sessões do SQLAlchemy
    seed.py                                   cria as tabelas e grava os dados da demonstração
    routers/laboratorios/alocacoes.py         as 3 rotas (camada HTTP)
    schemas/laboratorios/alocacoes.py         contratos JSON de entrada e saída (Pydantic) + RN05
    services/conflitos_alocacao.py            RN04 em funções puras
    services/notificacoes.py                  evento de e-mail (hoje só vai para o log)
    repositories/alocacoes_laboratorios.py    acesso aos dados: memória OU PostgreSQL
    repositories/catalogo_labs_mock.py        laboratórios, grades e docentes (dados de outras equipes)
    models/laboratorios.py                    tabelas e ENUMs (ORM)
    models/usuarios.py                        tabela usuarios (só para a chave estrangeira)
  tests/conftest.py                           fixture que roda os testes 2 vezes (memória e SQL)
  tests/test_alocacoes_laboratorios.py        os testes
  docker-compose.yml, Dockerfile, .env.example
```

Arquivos vazios (`auth.py`, `security.py`, `celery_app.py`, `equipamentos.py`)
são lugares reservados para outras equipes. `routers/laboratorios/dashboard.py`
é da Equipe 19 e **não** está ligado no `main.py` (o corpo é `pass`).

---

## Etapa 1. Rodar a API e os testes

**Objetivo:** ver a API funcionando antes de ler código.

**Mão na massa** (o Cline roda e mostra a saída):

```bash
cd backend-ifam
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
cp -n .env.example .env
```

Para estudar **sem Docker**, use o repositório em memória (não precisa
editar o `.env`, a variável de ambiente tem prioridade):

```bash
USE_IN_MEMORY_REPO=true .venv/bin/uvicorn app.main:app --reload --port 8000
```

> No shell **fish** a sintaxe é `env USE_IN_MEMORY_REPO=true .venv/bin/uvicorn ...`.

Em outro terminal:

```bash
curl http://localhost:8000/
curl http://localhost:8000/api/v1/laboratorios/alocacoes/pendentes
.venv/bin/pytest -v
```

Abra `http://localhost:8000/docs` (Swagger) no navegador e execute o
`GET /pendentes` por lá.

**Pontos a explicar:**

- `uvicorn` é o **servidor** (escuta a porta 8000). `app.main:app` quer dizer
  "o objeto `app` do arquivo `app/main.py`". FastAPI é o **framework** que
  decide qual função responde cada rota.
- O Swagger é gerado sozinho a partir das funções e dos schemas. Não foi
  escrito à mão.
- `pytest` deve mostrar **57 passed**. São 25 testes HTTP rodados duas vezes
  (memória e SQL) mais 7 testes da regra pura. Isso será explicado na Etapa 10.

**Perguntas de checagem:**

1. Quantos pedidos pendentes vieram? Algum veio com `conflito_detectado: true`?
2. Qual a diferença entre uvicorn e FastAPI?

<details><summary>Gabarito (só para o Cline)</summary>

1. Três: Redes (Lab 01), Web FullStack (Lab 02, semestral) e Blender (Lab 03).
   O Blender vem com `conflito_detectado: true` porque a "Introdução à
   Computação Gráfica" já está **Aprovada** no mesmo laboratório, sábado
   29/08, 18:30 a 20:10 (`repositories/alocacoes_laboratorios.py`, função `_seed`).
2. Uvicorn é o servidor ASGI que recebe a conexão HTTP. FastAPI é a aplicação
   que roteia, valida e serializa.

</details>

---

## Etapa 2. As camadas e o caminho de uma requisição

**Objetivo:** ter o mapa mental antes de abrir arquivo por arquivo.

**Explique este desenho** (é o coração do estudo, volte a ele sempre):

```
App (Axios)  PATCH /api/v1/laboratorios/alocacoes/{id}/status  {"status_alocacao": "Aprovada"}
   │
   ▼
uvicorn ──► FastAPI (main.py)
              │  middleware CORS
              │  acha a rota no router (routers/laboratorios/alocacoes.py)
              │
              │  resolve as dependências (core/deps.py):
              │    get_db ──────────────► abre uma Session do SQLAlchemy
              │    get_alocacao_repository ► memória OU SqlAlchemyAlocacaoRepository(session)
              │    get_current_user ─────► Administrador fixo (mock do SSO)
              │    get_admin_user ───────► RN02: não é admin? 403
              │
              │  valida o corpo com AlocacaoStatusUpdate (schemas/) ► RN05: 422
              ▼
         decidir_alocacao()  (router)
              │  repositorio.obter(id) ............... não existe? 404
              │  status != Pendente? ................. 409 "já analisada"
              │  aprovando? repositorio.listar_conflitos()
              │      └─ services/conflitos_alocacao.py (RN04)
              │      algum conflito ocupa a sala? .... 409 "Conflito de grade"
              │  repositorio.registrar_decisao() ..... UPDATE + COMMIT no PostgreSQL
              │  notificacoes.enfileirar_...() ....... log (mock da fila de e-mail)
              ▼
         AlocacaoStatusResponse ──► JSON 200
              │
         get_db fecha a sessão (finally)
```

**Comparação com o front, para fixar:**

| Front-end | Back-end |
| :--- | :--- |
| Tela (`screens/`) | Router (recebe o pedido e devolve a resposta) |
| Hook (`useAprovacoesAlocacoes`) | Repositório (o único que mexe nos dados) |
| `laboratoriosService.js` + mock com fallback | `AlocacaoRepository` com duas implementações (memória e SQL) |
| `utils/` (funções puras) | `services/conflitos_alocacao.py` (funções puras) |
| Validação do modal de rejeição | Schema Pydantic (`AlocacaoStatusUpdate`) |

**Perguntas de checagem:**

1. Em que camada está cada regra (RN02, RN04, RN05)? Por que não estão todas no router?
2. Quem é a **única** camada que sabe se os dados estão em memória ou no PostgreSQL?

<details><summary>Gabarito (só para o Cline)</summary>

1. RN02 numa dependência (`deps.py`), porque vale para todas as rotas. RN05 no
   schema, porque é validação do formato do pedido e o FastAPI devolve 422
   sozinho. RN04 numa função pura em `services/`, chamada pelo router, porque
   precisa consultar outros registros (estado do banco) e assim pode ser
   testada sem HTTP e sem banco. Ver Decisões 1, 2 e 4 em
   `docs/RF-LAB05_backend_decisoes.md`.
2. O repositório, escolhido em `deps.py::get_alocacao_repository`. Router,
   schemas e testes não sabem qual está ativo.

</details>

---

## Etapa 3. A porta de entrada: `main.py` e `config.py`

**Arquivos:** `app/main.py`, `app/core/config.py`, `.env.example`.

**Pontos a explicar:**

- `config.py:11` `Settings(BaseSettings)`: cada atributo é uma variável de
  ambiente com valor padrão. O Pydantic lê o `.env`, converte tipos
  (`"false"` vira `False`) e a variável do sistema vence o arquivo. `settings`
  é criado uma vez só (`@lru_cache`, linha 47).
- **Atenção:** o padrão no código é `USE_IN_MEMORY_REPO = True`, mas o
  `.env.example` traz `false`. Ou seja: sem `.env` a API sobe em memória; com
  o `.env` copiado ela tenta o PostgreSQL.
- `main.py:23` `lifespan`: código que roda **uma vez quando a API sobe**,
  antes do `yield`. Se o banco está ligado, chama `inicializar_banco()`
  (cria tabelas e dados). Em memória não faz nada.
- `main.py:42` CORS: o navegador bloqueia um site chamando outra origem
  (Expo Web em `localhost:8081` chamando `localhost:8000`). O middleware
  libera as origens de `CORS_ORIGINS`. O app no celular (Expo Go) não sofre
  CORS, só o navegador.
- `main.py:52` e `:63`: `/` e `/ping` (health check, usado pelo Docker).
- `main.py:72` `app.include_router(...)`: é aqui que as rotas do RF-LAB05
  passam a existir. Sem essa linha, as 3 rotas dariam 404.

**Mão na massa:** pare a API e suba **sem** a variável e com o `.env`
copiado (`USE_IN_MEMORY_REPO=false`) e sem PostgreSQL rodando. Observe o erro
de conexão no `lifespan`. Explique por que a API nem chega a subir.

**Perguntas de checagem:**

1. O que acontece se eu apagar a linha do `include_router`?
2. Por que o erro de banco aparece na subida, e não só na primeira requisição?

<details><summary>Gabarito (só para o Cline)</summary>

1. As rotas `/api/v1/laboratorios/...` deixam de existir (404) e somem do
   Swagger. `/` e `/ping` continuam.
2. Porque com `USE_IN_MEMORY_REPO=false` o `lifespan` chama
   `inicializar_banco()`, que executa `create_all` e precisa conectar. Se
   falha ali, a aplicação não termina de iniciar.

</details>

---

## Etapa 4. O router: as 3 rotas

**Arquivo:** `app/routers/laboratorios/alocacoes.py`.

**Pontos a explicar:**

- Linha 47: `APIRouter(prefix=..., tags=...)`. O prefixo evita repetir
  `/api/v1/laboratorios/alocacoes` em cada rota; a tag agrupa no Swagger.
- Linha 139, `GET /pendentes`: os parâmetros `tipo_alocacao` e
  `id_laboratorio` são **query string** (`?tipo_alocacao=Pontual`). Como o
  tipo é o ENUM `TipoAlocacaoLab`, um valor inválido vira 422 sozinho. Para
  cada pendente, chama `listar_conflitos` e monta a resposta com
  `_montar_pendente`.
- Linha 172, `GET /{id}/conflitos`: `id_alocacao: uuid.UUID` é **parâmetro de
  caminho**. UUID malformado vira 422; UUID válido inexistente vira 404
  (linha 185).
- Linha 191, `PATCH /{id}/status`: siga a função `decidir_alocacao` de cima
  para baixo com o aluno, na ordem das verificações: 404 → 409 "já analisada"
  → (só se aprovando) RN04 → grava → notifica → responde.
- Linha 230: `[c for c in listar_conflitos(alocacao) if c.ocupa_sala]`. A lista
  de conflitos inclui pedidos **Pendentes**, mas só os que **ocupam a sala**
  (`Aprovada`/`Em_Uso`) bloqueiam.
- `_montar_pendente` (linha 87): traduz o modelo do banco para o contrato
  JSON. Junta dados de 3 fontes (alocação, laboratório, grade, docente),
  transforma `softwares_solicitados` de texto `"A, B"` em lista, e monta
  `horario` como `"Noturno (18:30 - 20:10)"`.
- `response_model=`: o FastAPI filtra e valida a saída pelo schema. O que
  não está no schema não sai na resposta.
- `_admin: UsuarioAdmin`: o parâmetro nem é usado dentro da função. Ele existe
  só para **obrigar** a dependência de RBAC a rodar.

**Mão na massa** (Swagger ou curl):

```bash
B=http://localhost:8000/api/v1/laboratorios/alocacoes
curl "$B/pendentes?tipo_alocacao=Semestral"
curl "$B/pendentes?tipo_alocacao=Qualquer"                      # 422
curl "$B/999e4567-e89b-12d3-a456-426614174997/conflitos"         # Blender
curl -X PATCH "$B/999e4567-e89b-12d3-a456-426614174997/status" \
     -H 'Content-Type: application/json' -d '{"status_alocacao":"Aprovada"}'   # 409 RN04
```

> No fish, a primeira linha é `set B http://localhost:8000/api/v1/laboratorios/alocacoes`.

**Perguntas de checagem:**

1. Por que aprovar o Blender dá 409 e não 422?
2. Se eu aprovar o Redes duas vezes, o que acontece na segunda? Mostre a linha.
3. Para que serve o parâmetro `_admin` se ele não é usado?

<details><summary>Gabarito (só para o Cline)</summary>

1. 422 é "seu pedido está mal formado" (validação). O pedido do Blender está
   certo; o problema é o **estado** do sistema (sala ocupada). Isso é conflito
   com o estado atual: 409.
2. 409 "Esta solicitação já foi analisada. Status atual: Aprovada." (linhas 220-227).
3. Declarar o parâmetro faz o FastAPI executar `get_admin_user` antes da
   função. É assim que a RN02 vale para a rota.

</details>

---

## Etapa 5. Os schemas: o contrato JSON e a RN05

**Arquivo:** `app/schemas/laboratorios/alocacoes.py`.

**Pontos a explicar:**

- Schema Pydantic ≠ model do banco. O **model** (Etapa 8) é a tabela. O
  **schema** é o formato do JSON que entra ou sai. Separar permite mudar o
  JSON sem mexer no banco e vice-versa (ex.: `softwares_solicitados` é TEXT no
  banco e lista no JSON).
- Saída: `AlocacaoPendenteResponse` (linha 77), `AlocacaoEmConflito` (54),
  `AlocacaoStatusResponse` (156).
- Entrada: `AlocacaoStatusUpdate` (linha 105). O `@model_validator(mode="after")`
  (linha 125) roda depois de os campos serem convertidos e:
  - recusa qualquer status que não seja `Aprovada`/`Rejeitada`;
  - na rejeição, exige justificativa com pelo menos 10 caracteres
    **depois do `strip()`** (espaços não contam);
  - na aprovação, **apaga** a justificativa (`None`) mesmo que o app mande uma.
- Um `ValueError` lançado no validator vira **422** automaticamente, antes de
  o código do router rodar.
- `conflitos` e o endpoint `/conflitos` são uma **extensão** do contrato do
  `seq_06`, que só tinha o booleano. Ver Decisão 5.

**Mão na massa:**

```bash
curl -X PATCH "$B/999e4567-e89b-12d3-a456-426614174999/status" \
     -H 'Content-Type: application/json' \
     -d '{"status_alocacao":"Rejeitada","justificativa_rejeicao":"   curta  "}'
```

Leia com o aluno o JSON de erro (`detail[0].msg`).

**Perguntas de checagem:**

1. `"justificativa_rejeicao": "          "` (10 espaços) passa? Por quê?
2. Se o app mandar `{"status_alocacao": "Em_Uso"}`, qual é o código e quem responde?
3. Qual a diferença entre um schema e um model?

<details><summary>Gabarito (só para o Cline)</summary>

1. Não. Depois do `strip()` fica vazia: "A justificativa e obrigatoria..." (422).
2. 422. `Em_Uso` é um valor válido do ENUM, então passa a conversão de tipo,
   mas o `validar_decisao` recusa. O router nem é chamado.
3. Model = tabela do banco (SQLAlchemy). Schema = formato do JSON (Pydantic).

</details>

---

## Etapa 6. Injeção de dependências: `deps.py`

**Arquivo:** `app/core/deps.py`.

**Pontos a explicar:**

- **Injeção de dependência:** a rota diz "preciso de um repositório e de um
  admin" e o FastAPI entrega, chamando as funções certas. A rota não cria
  nada. Comparação com o front: é parecido com um componente que recebe
  `props` em vez de importar o service.
- Linhas 123-125: os aliases `UsuarioAdmin` e `RepositorioAlocacoes` são
  `Annotated[Tipo, Depends(funcao)]`, só para encurtar as assinaturas.
- `get_db` (linha 68): **uma sessão por requisição**. É um gerador: o que vem
  antes do `yield` roda antes da rota, o `finally` roda depois da resposta e
  fecha a sessão. A sessão só abre conexão no primeiro SQL, então no modo
  memória nunca conecta.
- `get_current_user` (linha 81): **mock**. Sempre devolve o Prof. Carlos
  Bento, Administrador. O login (RF-CORE01) é de outra equipe; quando entrar,
  só o corpo dessa função muda (ler o `Authorization: Bearer`, validar o JWT).
- `get_admin_user` (linha 93): **RBAC real**. Depende de `get_current_user`
  e lança 403 se o perfil não for Administrador. Hoje nunca dispara porque o
  mock é admin.
- `get_alocacao_repository` (linha 110): o **interruptor**. Lê
  `USE_IN_MEMORY_REPO` e devolve a instância única em memória ou um
  `SqlAlchemyAlocacaoRepository(db)` novo, com a sessão daquela requisição.

**Mão na massa (o aluno faz, depois desfaz):** troque `perfil=PERFIL_ADMINISTRADOR`
por `perfil=PERFIL_SOLICITANTE` no `_ADMIN_MOCK`, recarregue e chame
`/pendentes`. Veja o 403. Desfaça com `git checkout -- app/core/deps.py`.

**Perguntas de checagem:**

1. Quando o SSO de verdade entrar, quantos arquivos do RF-LAB05 mudam?
2. Existe teste automatizado do 403? (Procure em `tests/`.)
3. Em que momento a sessão do banco é fechada?

<details><summary>Gabarito (só para o Cline)</summary>

1. Só `deps.py`, e só o corpo de `get_current_user`. Routers, schemas e
   testes ficam iguais.
2. **Não.** Não há teste do 403 (RN02). É um ponto fraco honesto; a melhoria
   seria um teste com `app.dependency_overrides[get_current_user]` devolvendo
   um Solicitante.
3. No `finally` de `get_db`, depois de a resposta ser gerada, até se houver erro.

</details>

---

## Etapa 7. O repositório: memória e PostgreSQL atrás da mesma interface

**Arquivo:** `app/repositories/alocacoes_laboratorios.py`.

**Pontos a explicar:**

- Linha 60, `AlocacaoRepository(Protocol)`: o **contrato**. Quatro métodos:
  `listar_pendentes`, `obter`, `listar_conflitos`, `registrar_decisao`. Quem
  tiver esses métodos serve (duck typing tipado). Equivale ao service do front
  com fallback para o mock: a tela não sabe de onde veio o dado.
- Linha 51, `STATUS_NA_AGENDA = {Pendente, Aprovada, Em_Uso}`: quem entra na
  busca de conflito. `Rejeitada`, `Concluida` e `Cancelada` liberam a sala.
- `_seed()` (linha 103): os 4 registros da demonstração (3 pendentes + 1
  aprovada que gera o conflito do Blender). Os mesmos UUIDs servem para a
  memória e para o banco.
- `InMemoryAlocacaoRepository` (linha 174): um `dict` `{uuid: alocação}`. A
  instância é única (linha 370), então as decisões valem enquanto a API estiver
  no ar e **somem ao reiniciar**. Filtra e ordena em Python.
- `SqlAlchemyAlocacaoRepository` (linha 281): recebe a sessão da requisição.
  - `listar_pendentes` (298): monta um `select(...).where(...).order_by(...)`
    e o banco filtra e ordena.
  - `obter` (314): `session.get(Modelo, chave_primária)`.
  - `listar_conflitos` (319): o banco faz o **filtro grosso** (mesmo lab,
    outro id, status na agenda, horário sobreposto, com `JOIN` na grade) e a
    decisão fina (data vs. dia da semana) é feita em Python por
    `alocacoes_conflitam`. Assim a RN04 tem **uma única implementação** para os
    dois repositórios (Decisão 14).
  - `registrar_decisao` (351): altera os atributos do objeto e chama
    `self._session.commit()` (linha 364). **É aqui que o dado é gravado.**

**Perguntas de checagem:**

1. Aprovei o Redes com a API em memória e reiniciei. Ele volta a aparecer como pendente? E no PostgreSQL?
2. Por que a RN04 não foi escrita inteira em SQL dentro do repositório?
3. O docstring do arquivo (linhas 18-27) mostra um SQL. Ele é executado?

<details><summary>Gabarito (só para o Cline)</summary>

1. Em memória, volta: o `dict` é recriado com o seed. No PostgreSQL, não: o
   `UPDATE` foi confirmado com `commit`, e o seed só grava quando a tabela
   está vazia (`seed.py::semear`).
2. Para as duas implementações aplicarem exatamente a mesma regra e ela ser
   testável sem banco. O SQL só reduz os candidatos.
3. Não. É documentação do equivalente SQL; a consulta real é montada com
   `select()` do SQLAlchemy nas linhas 327-341.

</details>

---

## Etapa 8. A regra RN04: `conflitos_alocacao.py`

**Arquivo:** `app/services/conflitos_alocacao.py` (só 87 linhas, leia inteiro).

**Pontos a explicar:**

- São **funções puras**: recebem objetos, devolvem `bool`, não tocam banco
  nem HTTP. Por isso há testes que chamam direto, sem API.
- `horarios_se_sobrepoem` (linha 36): `a.inicio < b.fim and b.inicio < a.fim`.
  Intervalo **meio-aberto**: aula que termina 09:10 **não** conflita com aula
  que começa 09:10. Compara por intervalo, não por "mesmo slot": 07:30-09:10 e
  08:30-10:10 conflitam.
- `mesma_ocorrencia_no_calendario` (linha 45): se **qualquer** das duas for
  `Semestral`, compara o **dia da semana** (a aula se repete toda semana e a
  `data_reserva` guarda só o início do semestre). Se as duas forem `Pontual`,
  compara a **data**.
- `alocacoes_conflitam` (linha 65): mesma alocação → não; laboratório
  diferente → não; dia diferente → não; senão, decide pelo horário.

**Mão na massa:** desenhe com o aluno uma tabela de casos e confira cada um
nos testes do final de `tests/test_alocacoes_laboratorios.py`
(`test_horarios_encostados_nao_se_sobrepoem`, `test_semestral_conflita_pelo_dia_da_semana_em_datas_diferentes` etc.).

**Perguntas de checagem:**

1. Pontual sexta 28/08 07:30-09:10 × Semestral começando quarta 05/08, toda sexta, 08:00-09:40, mesmo lab. Conflita?
2. Dois pedidos **Pendentes** no mesmo horário: aparecem como conflito? Bloqueiam a aprovação?
3. Por que `<` e não `<=`?

<details><summary>Gabarito (só para o Cline)</summary>

1. Sim. Envolve semestral → compara dia da semana (sexta = sexta). Horários
   07:30-09:10 e 08:00-09:40 se sobrepõem.
2. Aparecem (Pendente está em `STATUS_NA_AGENDA`), mas **não bloqueiam**
   (`ocupa_sala` só é verdadeiro para Aprovada/Em_Uso). Quem aprovar primeiro
   passa a bloquear o outro. O Administrador decide.
3. Com `<=`, aulas encostadas (uma termina 09:10, outra começa 09:10)
   conflitariam, e isso é a grade normal do instituto.

</details>

---

## Etapa 9. O banco de dados: models, conexão, sessão, persistência

Esta é a etapa mais importante para a pergunta "como os dados são gravados?".
Pode dividir em duas sessões de estudo.

### 9.1 Models e ENUMs (`app/models/laboratorios.py`, `app/models/usuarios.py`)

- **ORM** (Object-Relational Mapping): cada classe é uma tabela, cada
  atributo é uma coluna, cada objeto é uma linha. Você escreve Python e o
  SQLAlchemy gera o SQL.
- Estilo SQLAlchemy 2.0: `Mapped[tipo] = mapped_column(...)`. `nullable`,
  `primary_key`, `ForeignKey(..., ondelete="RESTRICT")`, `server_default`
  (valor colocado pelo **banco**, como `CURRENT_TIMESTAMP`).
- Três tabelas do módulo: `laboratorios` (120), `grades_horarios` (160),
  `alocacoes_laboratorios` (186). Mais `usuarios`, declarada só porque a FK
  `id_usuario` exige que a tabela exista (Decisão 13).
- `_enum_ddl` (linha 91) com `values_callable`: sem isso o SQLAlchemy grava o
  **nome** do membro (`EM_USO`); o DDL do `seq_05` usa o **valor** (`Em_Uso`).
  Foi um bug encontrado ao ligar o PostgreSQL (Decisão 12).
- `ocupa_sala` (linha 262) é uma `@property`: não é coluna, é calculada.
- Não há `relationship()` (Decisão 7). As ligações são só pelas FKs.

### 9.2 Conexão: `app/database.py` e `DATABASE_URL`

- Anatomia da URL: `postgresql+psycopg://ifam:ifam@localhost:5432/ifam` =
  banco `postgresql`, driver `psycopg` (v3), usuário `ifam`, senha `ifam`,
  host `localhost`, porta `5432`, nome do banco `ifam`. Dentro do Docker o
  host vira `postgres` (nome do serviço no compose).
- `get_engine` (linha 27): a **engine** é o pool de conexões. Criada de forma
  **preguiçosa** (só na primeira vez que alguém pede), por isso o modo memória
  sobe sem banco. `pool_pre_ping=True` testa a conexão antes de usar.
- `get_session_factory` (linha 35): a fábrica de **sessões**. A sessão é a
  "conversa" com o banco durante uma requisição: guarda os objetos carregados,
  percebe o que mudou e só grava no `commit`.
  - `autoflush=False`, `autocommit=False`: nada vai ao banco sozinho.
  - `expire_on_commit=False`: depois do commit o objeto continua legível sem
    nova consulta. O router lê `atualizada.status_alocacao` depois do commit.

### 9.3 Persistência: o ciclo de vida de uma gravação

```
get_db()                 session = fábrica()            (ainda sem conexão)
repo.obter(id)           SELECT ... WHERE id_alocacao = ?   (BEGIN implícito)
router valida RN04       SELECT ... JOIN grades_horarios ...
repo.registrar_decisao   alocacao.status_alocacao = APROVADA   (só em memória do Python)
                         session.commit()  →  UPDATE ... ; COMMIT
get_db() finally         session.close()   (devolve a conexão ao pool)
```

Se algo der erro antes do `commit` (ex.: 409 da RN04), nada é gravado: a
sessão é fechada e a transação aberta é descartada.

### 9.4 Criação do schema e seed (`app/seed.py`)

- `criar_schema` (35): `Base.metadata.create_all(engine)` cria as tabelas e
  os tipos ENUM que ainda não existem. **Não altera** tabela existente (não é
  migração). Alembic fica para a Equipe do Core (Decisão 15).
- `semear` (43): **idempotente**. Se já existe qualquer alocação, não faz
  nada. Senão grava docentes, laboratórios e grades com `merge` e depois as
  alocações com `add_all`, e dá `commit`.
- `python -m app.seed --recriar`: apaga tudo e volta ao estado da demonstração.

### 9.5 Mão na massa sem Docker: ver o SQL que o repositório gera

Este script usa SQLite em memória (igual aos testes) e liga o `echo` da
engine para imprimir cada SQL. Não altera nada do projeto. Salve em
`/tmp/ver_sql.py` e rode de dentro de `backend-ifam/` com
`.venv/bin/python /tmp/ver_sql.py`:

```python
import sys; sys.path.insert(0, ".")
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from app.database import Base
from app.seed import semear
from app.repositories.alocacoes_laboratorios import SqlAlchemyAlocacaoRepository, ID_ALOCACAO_REDES
from app.models.laboratorios import StatusAlocacaoLab

engine = create_engine("sqlite://")
Base.metadata.create_all(engine)
Sessao = sessionmaker(bind=engine, expire_on_commit=False)
with Sessao() as s:
    semear(s)

engine.echo = True          # a partir daqui, todo SQL aparece no terminal
with Sessao() as s:
    repo = SqlAlchemyAlocacaoRepository(s)
    print("PENDENTES:", [a.disciplina for a in repo.listar_pendentes()])
    repo.registrar_decisao(ID_ALOCACAO_REDES, StatusAlocacaoLab.APROVADA)
```

Mostre ao aluno: o `SELECT ... WHERE status_alocacao = 'Pendente' ORDER BY criado_em`,
o `BEGIN (implicit)`, e que o `UPDATE` só traz as colunas que **mudaram**
(`status_alocacao`, `atualizado_em`), seguido de `COMMIT`.

### 9.6 Mão na massa com Docker (se a máquina tiver)

```bash
docker compose up -d postgres
.venv/bin/uvicorn app.main:app --reload --port 8000     # agora com USE_IN_MEMORY_REPO=false
docker compose exec postgres psql -U ifam -d ifam
```

No `psql`:

```sql
\dt
\dT+ status_alocacao_lab
SELECT disciplina, status_alocacao, justificativa_rejeicao FROM alocacoes_laboratorios;
```

Aprove o Redes pelo Swagger, rode o `SELECT` de novo, reinicie a API e
confirme que a decisão continua lá. No fim: `docker compose down -v` apaga o
volume, e a próxima subida recria tudo pelo seed.

**Perguntas de checagem:**

1. Qual linha do projeto efetivamente grava a decisão no banco?
2. O que é a engine, o que é a sessão e quantas sessões existem por requisição?
3. Para que serve `expire_on_commit=False`?
4. Se a equipe do Core acrescentar uma coluna em `alocacoes_laboratorios`, o `create_all` resolve?
5. Por que existe `models/usuarios.py` se usuários não são do RF-LAB05?

<details><summary>Gabarito (só para o Cline)</summary>

1. `self._session.commit()` em `repositories/alocacoes_laboratorios.py:364`.
2. Engine: o pool de conexões com o PostgreSQL, uma para a aplicação toda.
   Sessão: a unidade de trabalho que rastreia objetos e faz a transação. Uma
   por requisição (`get_db`).
3. Por padrão o commit "expira" os objetos e a próxima leitura de atributo
   faria um novo SELECT. Com `False`, o router lê o objeto atualizado sem
   voltar ao banco.
4. Não. `create_all` só cria o que não existe. Precisaria de migração
   (Alembic) ou `--recriar` (perdendo os dados).
5. Por causa da chave estrangeira `alocacoes_laboratorios.id_usuario →
   usuarios`. Sem a tabela o PostgreSQL não aceita o schema.

</details>

---

## Etapa 10. Dados de outras equipes e a notificação

**Arquivos:** `app/repositories/catalogo_labs_mock.py`, `app/services/notificacoes.py`.

**Pontos a explicar:**

- `catalogo_labs_mock.py`: laboratórios (RF-LAB01), grades (RF-LAB03) e
  docentes (RF-CORE05) são de outras equipes. Ficam em `dict`s com três
  funções de consulta (`obter_laboratorio`, `obter_grade`, `obter_docente`).
  `DocenteMock` tem os mesmos nomes de coluna do DDL para a troca ser fácil.
- **Limite conhecido (diga com honestidade na defesa):** no modo PostgreSQL,
  laboratórios, grades e docentes **estão no banco** (o seed grava, por causa
  das FKs), mas o router ainda monta a resposta lendo do **catálogo em
  memória**. Os dados e UUIDs são iguais, por isso a resposta não muda. A
  integração é trocar essas três funções por `session.get(...)`. Exceção: o
  repositório SQL já lê a grade do banco (`_grade_de`, linha 293) para a RN04.
- `notificacoes.py`: o `seq_07` manda o e-mail pela fila RabbitMQ/Celery, que
  não existe ainda. `montar_evento_decisao` monta o dado exato que a tarefa
  receberia; `enfileirar_decisao_alocacao` só **registra no log** e guarda em
  `_eventos_emitidos` (os testes conferem essa lista). Na integração, troca-se
  o corpo por `.delay(**evento)` (Decisão 6).

**Perguntas de checagem:**

1. Se a Equipe 12 mudar o nome de um laboratório direto no banco, a API mostra o nome novo hoje?
2. A API manda e-mail de verdade?

<details><summary>Gabarito (só para o Cline)</summary>

1. Não. O nome vem de `catalogo.obter_laboratorio`, que lê o `dict` em
   memória. É o limite conhecido da seção 6 de `RF-LAB05_backend_decisoes.md`.
2. Não. Só escreve no log `[MOCK fila_emails_transacionais] ...` e guarda o
   evento numa lista.

</details>

---

## Etapa 11. Os testes

**Arquivos:** `tests/conftest.py`, `tests/test_alocacoes_laboratorios.py`.

**Pontos a explicar:**

- `conftest.py:27` `@pytest.fixture(params=["memoria", "sqlalchemy"])`: todo
  teste que pede `client` roda **duas vezes**, uma por repositório. Por isso
  25 testes HTTP viram 50 execuções, mais 7 testes da regra pura = 57.
- `app.dependency_overrides[get_alocacao_repository] = ...`: troca a
  dependência só durante o teste. É a mesma injeção de dependência da Etapa 6
  sendo usada para testar.
- No modo `sqlalchemy`, o banco é **SQLite em memória** (`"sqlite://"`) com
  `StaticPool` (todas as sessões enxergam o mesmo banco). Não precisa de
  PostgreSQL para testar.
- Cada teste começa limpo: `repositorio_em_memoria.semear()` ou um banco novo,
  e `notificacoes.limpar_eventos()`.
- `TestClient(app)` faz requisições HTTP de mentira, sem subir o uvicorn.

**Mão na massa:**

```bash
.venv/bin/pytest -v -k "conflito"
.venv/bin/pytest -v -k "sqlalchemy"
```

Desafio para o aluno (opcional, desfazer depois): mude `<` para `<=` em
`horarios_se_sobrepoem`, rode o `pytest` e veja qual teste quebra.

**Perguntas de checagem:**

1. Por que testar nas duas implementações, e não só na de memória?
2. Os testes usam o PostgreSQL? Isso é um problema?

<details><summary>Gabarito (só para o Cline)</summary>

1. Para garantir que as duas aplicam as mesmas regras e devolvem o mesmo
   contrato. Se o repositório SQL divergir, o teste quebra (Decisão 14).
2. Não, usam SQLite. Cobre a lógica e o SQL gerado pelo ORM, mas não
   diferenças específicas do PostgreSQL (como os tipos ENUM nativos). Uma
   melhoria seria rodar os testes também contra o PostgreSQL do compose.

</details>

---

## Etapa 12. Integração com o front-end

**Arquivos (no outro repositório):** `frontend-ifam/src/core/services/api.js`,
`frontend-ifam/src/modules/laboratorios/services/laboratoriosService.js`.

**Pontos a explicar:**

- `api.js`: o Axios usa `baseURL` de `app.json` (`expo.extra.apiBaseUrl`,
  padrão `http://localhost:8000`). No celular, `localhost` é o próprio
  celular, então o código troca pelo IP da máquina quando o Expo roda em LAN.
  Por isso a API sobe com `--host 0.0.0.0`.
- `laboratoriosService.js`: `ROTA_ALOCACOES = '/api/v1/laboratorios/alocacoes'`
  e as chamadas `api.get('/pendentes')`, `api.get('/{id}/conflitos')`,
  `api.patch('/{id}/status')`. Se a API não responde, cai no mock e o app
  mostra a faixa amarela.
- O erro do back chega no front em `error.response.status` e
  `error.response.data.detail`. É assim que a tela mostra a mensagem da RN04 (409).
- CORS só importa no Expo Web (navegador), não no Expo Go.

**Exercício de fluxo completo** (no estilo do professor). Peça ao aluno para
narrar, abrindo cada arquivo, os dois casos:

1. "Apertei **Aprovar** no card do Blender. O que acontece até aparecer o alerta?"
2. "Apertei **Rejeitar**, escrevi 'ok' e confirmei. E se eu escrever uma justificativa válida?"

<details><summary>Gabarito (só para o Cline)</summary>

1. Card → hook → `laboratoriosService.aprovarAlocacao` → `PATCH .../status`
   `{"status_alocacao":"Aprovada"}` → `get_db`, `get_alocacao_repository`,
   `get_admin_user` → schema OK → `decidir_alocacao` → `obter` → é Pendente →
   `listar_conflitos` acha a "Introdução à Computação Gráfica" com
   `ocupa_sala=True` → `HTTPException 409` com "Conflito de grade (RN04)..."
   → nada gravado → front recebe 409 e mostra o diálogo com o `detail`.
2. "ok" tem menos de 10 caracteres: o modal do front já barra (validação no
   front). Se chegasse ao back, o `validar_decisao` devolveria 422. Com
   justificativa válida: `registrar_decisao` grava `Rejeitada` + texto +
   `atualizado_em`, `commit`, evento `Alocacao_Rejeitada` com a justificativa
   no log, resposta 200 "Alocação rejeitada. Justificativa enviada ao docente.",
   e o pedido some da lista de pendentes.

</details>

---

## Etapa 13. Simulado final

O Cline faz as perguntas **uma por vez**, sem mostrar a lista inteira, e dá
nota de 0 a 2 para cada resposta (0 = não sabe, 1 = sabe mas não mostra no
código, 2 = explica e abre o arquivo certo).

1. Qual é a arquitetura do back-end? Por que separar router, repositório e service?
2. Mostre onde a API decide se usa memória ou banco.
3. Como a API se conecta ao PostgreSQL? Mostre a URL e onde ela é lida.
4. Mostre a linha que grava no banco. O que acontece se der erro antes dela?
5. Como as tabelas são criadas? E se o schema mudar?
6. Onde está a RN04? Explique o caso semestral.
7. Por que um pedido pendente com conflito ainda pode ser aprovado em certos casos?
8. Onde está a RN05? Por que ela é 422 e a RN04 é 409?
9. O login é real? O que muda quando o SSO entrar?
10. Como os testes rodam sem PostgreSQL? Por que 57 testes?
11. O que é mock no back-end hoje e onde está cada fronteira?
12. Cite uma limitação do código e como você resolveria.

<details><summary>Gabarito (só para o Cline): pontos esperados na 7 e na 12</summary>

- **7:** quando o conflito é com outro pedido **Pendente** (não ocupa a sala).
  Só Aprovada/Em_Uso bloqueiam.
- **12** (qualquer uma, com o porquê):
  - **Concorrência:** dois administradores aprovando ao mesmo tempo dois
    pedidos que conflitam podem passar os dois pela RN04, porque a checagem e
    o `UPDATE` não são atômicos. Solução: `SELECT ... FOR UPDATE`
    (`with_for_update()`) ou restrição de exclusão no PostgreSQL.
  - **N+1 consultas** em `/pendentes`: uma consulta de conflitos por pedido.
    Solução: buscar os candidatos de uma vez.
  - Router lê laboratório/grade/docente do catálogo em memória mesmo no modo banco.
  - Sem teste do 403 (RN02).
  - `create_all` em vez de Alembic.
  - `atualizado_em` é preenchido à mão no repositório (não há `onupdate`).

</details>

---

## Fim

Quando o aluno terminar o simulado, o Cline deve:

1. Listar os tópicos em que ele tirou 0 ou 1 e sugerir reler a etapa correspondente.
2. Lembrar que a explicação arquivo por arquivo, mais longa, está na nota
   "RF-LAB05 backend (código explicado)" (pasta `notas-obsidian/` do
   repositório de estudo).
3. Parar a API (`Ctrl+C`) e, se usou Docker, perguntar se pode rodar
   `docker compose down`.

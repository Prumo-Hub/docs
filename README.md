# Prumo-Hub

**Um hub de produtividade para o dia a dia de trabalho.**

O Prumo-Hub reúne, em um só lugar, ferramentas que ajudam equipes de atendimento e operação a trabalhar com mais rapidez, menos erro e mais padronização.

> O nome vem de *prumo*: o instrumento que garante que algo esteja alinhado e no lugar certo. É a ideia do projeto: manter documentos, processos e cálculos sempre no padrão.

---

## A ideia

No trabalho do dia a dia, muitas tarefas se repetem e dependem de atenção humana:

- preencher contratos e termos à mão, com risco de esquecer um campo ou digitar errado;
- escrever descrições de processos de memória, cada pessoa de um jeito;
- calcular multas contratuais em planilhas ou na calculadora, sem um critério único;
- procurar em vários arquivos como um processo interno deve ser feito.

O Prumo-Hub resolve isso com um princípio simples:

> **O administrador configura. O usuário executa.**

O admin define modelos, textos padrão, regras de cálculo e documentação. Quem usa no dia a dia recebe telas simples e guiadas, em que só é possível preencher o que realmente varia.

## Os módulos

### 1. Manipulador de documentos
Gera contratos e termos a partir de modelos. O usuário **preenche um formulário** em vez de editar o documento manualmente, e o sistema valida os dados (CPF, CNPJ, datas, campos obrigatórios) antes de gerar o arquivo.

O admin envia um modelo `.docx` com os marcadores já definidos (por exemplo, `{{nome_cliente}}`). O sistema **escaneia o arquivo**, descobre os marcadores e sugere os campos do formulário automaticamente.

### 2. Padronizador de processos
Guarda processos com **título e descrição padrão**. O usuário escolhe o processo e edita apenas os campos variáveis, o que garante que a descrição siga sempre o mesmo padrão. O admin cadastra os processos escrevendo direto no sistema ou importando um arquivo.

### 3. Calculadora de multa de internet
O usuário informa a **data da última atualização do contrato**. O sistema devolve o **valor total da multa**, os **meses restantes** e os **meses já utilizados**, com a memória de cálculo. As regras de negócio são configuradas pelo admin.

### 4. Calculadora de multa de telefonia
Funciona como a de internet, com regras próprias. As duas compartilham o mesmo motor de regras.

### 5. Wiki AI
Um assistente de IA que conhece os processos internos e orienta como executá-los, **com base na documentação cadastrada**. Ele cita as fontes e avisa quando não encontra a informação, em vez de inventar uma resposta.

## Quem usa

| Perfil | Acesso | O que faz |
|---|---|---|
| **Administrador** | Com login | Configura modelos, processos, regras de multa e a base da Wiki AI |
| **Usuário** | Sem login | Usa os módulos: preenche formulários, escolhe processos, calcula multas e consulta a Wiki AI |

Nesta fase, usuários comuns **não precisam de login**. Só o administrador se autentica. Por isso, o recomendado é publicar o sistema em rede interna ou atrás de VPN.

## Tecnologias

- **API:** Node.js, Express e MongoDB (Mongoose)
- **Validação:** Zod
- **Autenticação do admin:** JWT (access token + refresh token com rotação), senhas com bcrypt
- **Documentos:** `docxtemplater` + `pizzip`
- **Wiki AI:** RAG (busca nos documentos + resposta gerada só com base neles)
- **Front-end (planejado):** React

## Status do projeto

Em desenvolvimento.

- [x] Base da API: configuração, MongoDB, autenticação do admin, gestão de administradores, health check e seed
- [ ] Manipulador de documentos *(em andamento: próximo módulo)*
- [ ] Padronizador de processos
- [ ] Calculadora de multa de internet
- [ ] Calculadora de multa de telefonia
- [ ] Wiki AI
- [ ] Front-end

## Como rodar a API

Pré-requisitos: Node.js (LTS) e MongoDB (local ou via Docker).

```bash
cd prumo-hub/api
npm install
cp .env.example .env     # preencha as variáveis, incluindo ADMIN_NAME, ADMIN_EMAIL e ADMIN_PASSWORD
npm run seed:admin       # cria o primeiro administrador
npm run dev              # sobe a API
```

A API fica em `http://localhost:3333/api/v1`. Para conferir se está no ar:

```bash
curl http://localhost:3333/api/v1/health
```

Login do administrador:

```bash
curl -X POST http://localhost:3333/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@prumo.local","password":"sua-senha"}'
```

## Organização das rotas

- **Rotas de uso** (públicas, com rate limit): `/api/v1/<modulo>/...`
- **Rotas de configuração** (somente admin, com token): `/api/v1/admin/<modulo>/...`

## Princípios do projeto

- **Configurável sem mexer no código:** modelos, textos e regras são cadastrados pelo admin.
- **Versionado:** modelos e regras de multa têm versões, e cada documento ou cálculo registra a versão usada.
- **Transparente:** o cálculo de multa mostra a memória de cálculo.
- **Responsável com dados:** os dados preenchidos nos formulários não são guardados nem registrados em log (LGPD).
- **IA com fonte:** o Wiki AI só responde com base na documentação e indica de onde tirou a resposta.

## Documentação

- `AGENTS.md`: convenções, segurança e regras de negócio para quem desenvolve (inclusive agentes de IA)
- `docs/modules/documentos.md`: especificação do módulo de documentos
- Documento de requisitos funcionais por módulo (Claude Docs)

## Licença

A definir.

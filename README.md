# Rolê API — Sprint Compliance & Quality Assurance

## Sobre o projeto

O **Rolê** é uma aplicação de gestão de eventos sociais desenvolvida durante o Challenge FIAP. A API permite que usuários criem e participem de eventos, publiquem conteúdo, comentem e adicionem amigos.

**API em produção:** `https://roleapl-production-3c2c.up.railway.app`  
**Documentação (Swagger):** `https://roleapl-production-3c2c.up.railway.app/docs`  
**Tecnologia:** Python · FastAPI · PostgreSQL (Railway)

---

## Parte A — Testes Manuais (Azure Boards)

Os testes manuais foram cadastrados no Azure Boards como **Test Cases**, cobrindo as funcionalidades principais do sistema.

**Link do Azure Boards:** [https://dev.azure.com/RM559223/Rolê]

### Casos de Teste

| ID | Título | Funcionalidade |
|----|--------|----------------|
| CT-01 | Cadastro de usuário com dados válidos | Usuários |
| CT-02 | Cadastro com e-mail duplicado (negativo) | Usuários |
| CT-03 | Criação de Rolê com dados válidos | Roles/Eventos |
| CT-04 | Listagem de todos os Roles | Roles/Eventos |
| CT-05 | Confirmar participação em Rolê | Participações |
| CT-06 | Criar publicação em Rolê | Publicações |
| CT-07 | Comentar em publicação | Comentários |
| CT-08 | Solicitar amizade entre usuários | Amizades |
| CT-09 | Atualizar dados de usuário | Usuários |
| CT-10 | Excluir usuário e verificar remoção | Usuários |

Cada Test Case contém:
- **Dados de entrada** controlados e predefinidos
- **Dados de saída esperados** (status HTTP + campos do body)
- **Passos detalhados** de execução

---

## Parte B — Testes Automatizados (Postman)

A automação foi realizada via **Postman**, cobrindo os principais fluxos da API com dados controlados e variáveis encadeadas entre os testes.

**Collection:** `ROLE_Postman_Collection.json`

### Casos de Teste Automatizados

| ID | Endpoint | Método | O que valida |
|----|----------|--------|--------------|
| TA01 | `/usuarios/` | POST | Criação de usuário · status 201 · campos nome e email |
| TA02 | `/usuarios/{id}` | GET | Busca por ID · campos obrigatórios presentes |
| TA03 | `/roles/` | POST | Criação de rolê · status 201 · título e local corretos |
| TA04 | `/roles/` | GET | Listagem · array não vazio · campos obrigatórios |
| TA05 | `/participacoes/` | POST | Participação confirmada · status e id_usuario corretos |
| TA06 | `/publicacoes/` | POST | Publicação criada · conteúdo e id corretos |
| TA07 | `/comentarios/` | POST | Comentário criado · conteúdo correto |
| TA08 | `/usuarios/{id}` | PUT | Atualização de nome e bio |

**Total de assertions:** 36  
**Resultado da execução:** Passed: 36 · Failed: 0 · Errors: 0

### Como executar os testes

1. Abra o **Postman**
2. Clique em **Import** e selecione o arquivo `ROLE_Postman_Collection.json`
3. A variável `baseUrl` já está configurada com a URL de produção
4. Vá em **Collections → Rolê API → Run collection**
5. Execute na ordem exibida (os testes são encadeados — o `id` gerado no TA01 alimenta os seguintes)

---

## Estrutura do repositório (branch develop)

```
/
├── README.md
└── ROLE_Postman_Collection.json
```

---

## Integrantes

| Nome | RM |
|------|----|
| [Yuri Ferreira] | [RM 559223] |
| [Joao Vitor] | [RM 559223] |

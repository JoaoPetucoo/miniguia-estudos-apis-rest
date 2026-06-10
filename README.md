# 📚 Miniguia de Estudos — APIs REST com NotebookLM

## 🎯 Contexto e Objetivos

Este repositório foi criado como entrega do Desafio de Projeto da DIO, proposto no bootcamp de IA Generativa. O objetivo é usar o **NotebookLM** como ferramenta de aprendizagem ativa para construir um caderno temático sobre **APIs REST**, aliando curadoria de fontes, engenharia de prompts e organização do conhecimento.

**Objetivos de estudo:**
- Compreender os princípios fundamentais do estilo arquitetural REST
- Entender os métodos HTTP (GET, POST, PUT, DELETE, PATCH) e seus usos
- Aprender sobre autenticação em APIs (API Key, OAuth, JWT)
- Conhecer boas práticas de design e versionamento de APIs
- Entender como documentar APIs com OpenAPI/Swagger

---

## 🔗 Curadoria de Fontes

As fontes abaixo foram selecionadas por serem abertas, em texto/PDF e diretamente relevantes ao tema:

| # | Fonte | Link |
|---|-------|------|
| 1 | RESTful Web Services — Roy Fielding (dissertação original) | https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm |
| 2 | MDN Web Docs — HTTP Methods | https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Methods |
| 3 | OpenAPI Specification — Documentação oficial | https://swagger.io/specification/ |
| 4 | REST API Tutorial | https://restfulapi.net/ |
| 5 | JWT.io — Introdução a JSON Web Tokens | https://jwt.io/introduction |

---

## 🧪 Engenharia de Prompts e Cicatrizes

### Prompts testados no NotebookLM

**Prompt 1 — Conceito geral:**
> "O que é uma API REST e quais são os seus princípios fundamentais segundo as fontes carregadas?"

*Resultado:* Boa resposta com citação direta da dissertação de Fielding, destacando os 6 princípios REST (stateless, client-server, cache, uniform interface, layered system, code on demand).

---

**Prompt 2 — Comparação:**
> "Qual a diferença entre REST e SOAP segundo as fontes? Quais são as vantagens do REST?"

*Resultado:* Resposta parcial — o NotebookLM indicou que as fontes carregadas não cobriam SOAP diretamente. **Cicatriz:** precisei adicionar uma fonte extra sobre SOAP para obter comparação satisfatória.

---

**Prompt 3 — Aplicação prática:**
> "Como funciona a autenticação com JWT em uma API REST? Me dê um exemplo de fluxo."

*Resultado:* Resposta detalhada com base no jwt.io, descrevendo o fluxo: cliente envia credenciais → servidor gera token → cliente usa token no header `Authorization: Bearer <token>`.

---

**Prompt 4 — Glossário:**
> "Com base nas fontes, crie um glossário com os 10 principais termos relacionados a APIs REST."

*Resultado:* Excelente — gerou glossário completo e bem referenciado. Usado diretamente na seção abaixo.

---

**Prompt 5 — Revisão (reutilizável):**
> "Me faça 5 perguntas de revisão sobre APIs REST para testar meu conhecimento, com respostas ao final."

*Resultado:* Ótimo para revisão ativa. Recomendo usar esse prompt sempre antes de uma prova ou entrevista.

---

### Dificuldades encontradas
- O NotebookLM trabalha **apenas com as fontes carregadas** — respostas sobre tópicos não cobertos pelas fontes são limitadas ou negadas.
- Fontes em PDF grandes precisam ser divididas para melhor indexação.
- Prompts muito abertos geram respostas genéricas; prompts específicos e contextualizados geram muito mais valor.

---

## 📖 Miniguia de Estudo (Entrega Final)

### Resumos Estruturados

#### O que é REST?
REST (Representational State Transfer) é um estilo arquitetural para sistemas distribuídos, definido por Roy Fielding em 2000. Não é um protocolo, mas um conjunto de restrições que, quando seguidas, tornam uma API mais simples, escalável e interoperável.

#### Os 6 Princípios REST
1. **Client-Server** — separação entre cliente e servidor
2. **Stateless** — cada requisição é independente, sem estado salvo no servidor
3. **Cache** — respostas podem ser cacheadas para melhor desempenho
4. **Uniform Interface** — interface padronizada entre componentes
5. **Layered System** — arquitetura em camadas transparente ao cliente
6. **Code on Demand** *(opcional)* — servidor pode enviar código executável ao cliente

#### Métodos HTTP
| Método | Uso |
|--------|-----|
| GET | Buscar recursos |
| POST | Criar recursos |
| PUT | Atualizar recurso completo |
| PATCH | Atualizar recurso parcialmente |
| DELETE | Remover recurso |

#### Autenticação
- **API Key** — chave simples enviada no header ou query string
- **OAuth 2.0** — delegação de acesso via tokens
- **JWT (JSON Web Token)** — token assinado com payload de claims; enviado no header `Authorization: Bearer <token>`

#### Boas Práticas
- Usar substantivos no plural nas rotas (`/users`, `/products`)
- Versionar a API (`/api/v1/users`)
- Retornar códigos HTTP corretos (200, 201, 400, 401, 404, 500)
- Documentar com OpenAPI/Swagger

---

### 📝 Glossário

| Termo | Definição |
|-------|-----------|
| API | Interface de Programação de Aplicações — contrato entre sistemas |
| REST | Estilo arquitetural para APIs baseado em HTTP |
| Endpoint | URL específica que representa um recurso da API |
| Recurso | Entidade exposta pela API (ex: usuário, produto) |
| Stateless | Sem estado — cada requisição é independente |
| JWT | Token compacto e seguro para autenticação |
| OAuth | Protocolo de autorização baseado em tokens |
| Status Code | Código numérico HTTP que indica o resultado da requisição |
| Payload | Corpo dos dados enviados ou recebidos em uma requisição |
| Swagger | Ferramenta para documentação de APIs REST (padrão OpenAPI) |

---

### ♻️ Prompts Reutilizáveis para Revisão

```
1. "Explique o princípio [NOME] do REST com um exemplo prático."

2. "Qual método HTTP devo usar para [AÇÃO] e por quê?"

3. "Me mostre um exemplo de fluxo completo de autenticação com JWT."

4. "Quais são as boas práticas para nomear endpoints de uma API REST?"

5. "Me faça 5 perguntas de revisão sobre APIs REST com gabarito."

6. "Qual a diferença entre autenticação e autorização em APIs?"

7. "Quando devo usar PUT e quando devo usar PATCH?"
```

---

## 🛠️ Tecnologias e Ferramentas
- [NotebookLM](https://notebooklm.google.com/) — curadoria e estudo com IA
- [GitHub](https://github.com/) — repositório e portfólio

---

*Projeto desenvolvido como parte do bootcamp de IA Generativa na [DIO](https://www.dio.me/).*

# API do Linear

Scripts em Node.js para criar e consultar chamados no [Linear](https://linear.app) pela API GraphQL.

- Cria um chamado com título, descrição e arquivos anexados.
- Lista os times da organização.
- Lista os chamados de um time.

## Como usar

Você precisa do Node.js 18 ou mais novo e de uma chave de API do Linear.

```bash
git clone https://github.com/LucasS059/LOGICA-API-LINEAR.git
cd LOGICA-API-LINEAR
npm install
cp .env.example .env
```

Preencha o `.env`:

```
LINEAR_API_KEY=sua_chave
TEAM_ID=id_do_time
```

| Comando | O que faz |
| --- | --- |
| `node consultaTeams.js` | Mostra os times e o ID de cada um |
| `node consultaIssuesTime.js` | Mostra os chamados do time |
| `node CriaIssues.js` | Pergunta os dados e cria o chamado |

## Como os anexos funcionam

O script cria o chamado, pede ao Linear um endereço de envio, manda o arquivo para ele e depois liga o arquivo ao chamado.

```mermaid
sequenceDiagram
    participant S as Script
    participant L as API do Linear
    participant A as Armazenamento
    S->>L: Cria o chamado
    L-->>S: ID do chamado
    S->>L: Pede o endereço de envio
    L-->>S: Endereço temporário
    S->>A: Envia o arquivo
    S->>L: Liga o arquivo ao chamado
```

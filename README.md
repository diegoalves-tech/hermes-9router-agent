# Hermes Agent + 9router (Rotação de Tokens)

Configuração que integra o **Hermes Agent** ao roteador **9router** para gerenciar múltiplas chaves de API e alternar tokens automaticamente, evitando que o agente trave por limite de requisições (*rate limit*).

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Hermes Agent](https://img.shields.io/badge/Hermes_Agent-10A37F?style=for-the-badge&logo=openai&logoColor=white)
![9router](https://img.shields.io/badge/9router-Proxy-FF6B00?style=for-the-badge)

---

## Por que essa integração existe

Quando um agente de IA executa tarefas com ferramentas (*tools*), ele faz várias chamadas seguidas para o modelo raciocinar, rodar comandos e verificar resultados. Em chaves gratuitas ou com cotas baixas, esse fluxo bate rápido no erro `HTTP 429 (Too Many Requests)` e interrompe a execução no meio.

Para contornar isso, o **9router** entra como um proxy local entre o Hermes e os provedores de LLM. O agente envia todas as requisições para um único endereço local e o roteador cuida de distribuir as chamadas e trocar o token por baixo dos panos quando alguma chave atinge o limite.

---

## Como funciona na prática

```text
+--------------------+      1. Requisição LLM       +--------------------------+
|                    | ---------------------------> |                          |
|    Hermes Agent    |      (Endpoint local)        |         9router          |
| (Raciocínio/Tools) | <--------------------------- |  (Gerenciador de Pool)   |
+--------------------+      4. Resposta final       +------------+-------------+
                                                                 |
                                        2. Escolhe token ativo   | 3. Troca se der 429
                                                                 v
                                             +-----------------------------------+
                                             |     Pool de Chaves / Provedores   |
                                             |  [Token 01] [Token 02] [Token N]  |
                                             +-----------------------------------+
```

1. **Endpoint único:** O Hermes aponta para a URL local onde o 9router está rodando, sem precisar saber quais chaves existem.
2. **Distribuição:** O 9router recebe a requisição e encaminha usando um dos tokens disponíveis no pool.
3. **Troca automática (*fallback*):** Se uma chave estourar o limite de requisições por minuto ou retornar erro de cota, o roteador passa a chamada para o próximo token válido.
4. **Execução contínua:** O Hermes recebe a resposta e continua a tarefa normalmente, sem perder o contexto da sessão.

---

## O que essa estrutura resolve

* **Rotação de API Keys:** Alterna entre várias chaves para dividir o volume de requisições.
* **Continuidade nas tarefas:** Evita que automações longas quebrem por erro `429`.
* **Chaves isoladas do agente:** Toda a configuração de tokens fica centralizada no 9router, facilitando adicionar ou remover chaves depois.
* **Logs no terminal:** Dá para acompanhar direto na saída do 9router qual token respondeu e quando houve troca de rota.

---

## Demonstração

### 1. 9router gerenciando e alternando os tokens
<img width="1598" height="747" alt="image" src="https://github.com/user-attachments/assets/3b3c07d1-fda4-4e63-9575-1fe60b62e5be" />



### 2. Hermes Agent rodando via roteador

<img width="1600" height="801" alt="image" src="https://github.com/user-attachments/assets/db2daee7-3d7c-4fea-ab95-41188a6ed913" />


## Estrutura dos arquivos

```text
hermes-9router-agent/
├── config/
│   └── 9router.example.json   # Modelo de configuração das rotas e pool de chaves
├── scripts/
│   └── start.sh               # Script para subir o roteador e o agente
├── .env.example               # Exemplo das variáveis de ambiente (sem chaves reais)
├── .gitignore                 # Impede o envio de arquivos sensíveis (.env, logs)
└── README.md
```

---

## Como rodar localmente

### Pré-requisitos
* **Hermes Agent** instalado
* **9router** configurado no ambiente
* Duas ou mais chaves de API válidas

### Passo a passo

1. Clone o repositório:
   ```bash
   git clone [https://github.com/diegoalves-tech/hermes-9router-agent.git](https://github.com/diegoalves-tech/hermes-9router-agent.git)
   cd hermes-9router-agent
   ```

2. Crie o arquivo `.env` a partir do exemplo e coloque suas chaves reais (o `.env` está no `.gitignore` para não subir ao GitHub):
   ```bash
   cp .env.example .env
   ```

3. Inicie o **9router** carregando o pool de tokens configurado.

4. Na configuração do **Hermes Agent**, altere a URL base da API (*Base URL*) para o endereço local do 9router (ex.: `http://localhost:PORTA/v1`) e inicie o agente.

---

## Autor

**Diego Santos** — Estudante de Desenvolvimento de Sistemas no SENAI.  
[LinkedIn](https://www.linkedin.com/in/diego-santos-9329ba273)

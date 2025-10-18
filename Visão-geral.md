1. Contexto
A solução de monitoramento de ruído proporciona a coleta ...(fazer junto com o pessoal)é um s composto por 2 ambientes.
* Estação de monitoramento
* Servidor para armazenar e exibir os dados

2. Big picture
<img width="1494" height="688" alt="image" src="https://github.com/user-attachments/assets/22bcb36d-5634-42be-9f65-e744e883118a" />


3. Componentes


## 🧱 Diagrama de Componentes — Exemplo

```mermaid
graph LR
    %% Camadas do sistema
    subgraph Frontend
        UI[SPA Angular]
    end

    subgraph Backend
        API[.NET API]
        Service[Service Layer]
    end

    subgraph Infraestrutura
        DB[(PostgreSQL)]
        MQ[(RabbitMQ)]
        Cache[(Redis)]
    end

    %% Conexões e protocolos
    UI -->|HTTPS| API
    API -->|TCP| Service
    Service -->|PostgreSQL Protocol| DB
    Service -->|AMQP| MQ
    Service -->|TCP| Cache

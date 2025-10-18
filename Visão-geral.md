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


## 🌐 Diagrama de Componentes — Ambientes Industrial e On-Premises

```mermaid
graph TB
    %% =======================
    %% AMBIENTE 1: COMPUTADOR INDUSTRIAL
    %% =======================
    subgraph Industrial[🏭 Ambiente Computador Industrial]
        LV[Componente LabView]
        FileBin[(file.bin)]
        MsgBin[(mensagem.bin)]
        PubApp[Aplicação C# - Publisher]
        CfgSono[Aplicação C# - Config Sonômetro]
        CfgVaisala[Aplicação Python - Config Vaisala]

        %% Fluxos de escrita
        LV -->|Escreve| FileBin
        LV -->|Escreve| MsgBin

        %% Execuções
        LV -->|Executa| PubApp
        LV -->|Executa| CfgSono
        LV -->|Executa| CfgVaisala

        %% Leituras
        PubApp -->|Lê| FileBin
        PubApp -->|Lê| MsgBin
    end

    %% =======================
    %% AMBIENTE 2: ON-PREMISES
    %% =======================
    subgraph OnPrem[🏢 Ambiente dB - On-Premises]
        Backend[Aplicação C# - Backend]
        NanoMQ[(Aplicação NanoMQ - Broker MQTT)]
        DB[(Banco de Dados PostgreSQL)]
        Site[Website]

        %% Comunicação entre Publisher e Backend
        PubApp -->|HTTPS| Backend

        %% MQTT Publish/Subscribe
        PubApp -->|Publica evento (MQTT)| NanoMQ
        Backend -->|Escuta evento (MQTT)| NanoMQ

        %% Conexão com Banco de Dados
        Backend -->|JDBC| DB

        %% Comunicação Website ↔ Backend
        Site <--> |WebSocket| Backend
    end


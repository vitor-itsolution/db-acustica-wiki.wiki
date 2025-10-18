1. Contexto
A solução de monitoramento de ruído proporciona a coleta ...(fazer junto com o pessoal)é um s composto por 2 ambientes.
* Estação de monitoramento
* Servidor para armazenar e exibir os dados

2. Big picture
<img width="1494" height="688" alt="image" src="https://github.com/user-attachments/assets/22bcb36d-5634-42be-9f65-e744e883118a" />


3. Componentes


## 🌐 Diagrama de Componentes — Ambientes Industrial e On-Premises

```mermaid
graph TB
    %% =======================
    %% AMBIENTE 1: COMPUTADOR INDUSTRIAL
    %% =======================
    subgraph Industrial [Ambiente Computador Industrial]
        LV[Componente LabView]
        FileBin[(file.bin)]
        MsgBin[(mensagem.bin)]
        PubApp[Aplicacao C# - Publisher]
        CfgSono[Aplicacao C# - Config Sonometro]
        CfgVaisala[Aplicacao Python - Config Vaisala]

        %% Fluxos de escrita
        LV -->|Escreve| FileBin
        LV -->|Escreve| MsgBin

        %% Execucoes
        LV -->|Executa| PubApp
        LV -->|Executa| CfgSono
        LV -->|Executa| CfgVaisala

        %% Leituras
        PubApp -->|Le| FileBin
        PubApp -->|Le| MsgBin
    end

    %% =======================
    %% AMBIENTE 2: ON-PREMISES
    %% =======================
    subgraph OnPrem [Ambiente dB - On-Premises]
        Backend[Aplicacao C# - Backend]
        NanoMQ[(Aplicacao NanoMQ - Broker MQTT)]
        DB[(Banco de Dados PostgreSQL)]
        Site[Website]

        %% Comunicacao entre Publisher e Backend
        PubApp -->|HTTPS| Backend

        %% MQTT Publish/Subscribe
        PubApp -->|Publica_evento_MQTT| NanoMQ
        Backend -->|Escuta_evento_MQTT| NanoMQ

        %% Conexao com Banco de Dados
        Backend -->|JDBC| DB

        %% Comunicacao Website <-> Backend
        Site <--> |WebSocket| Backend
    end

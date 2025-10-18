1. Contexto
A solução de monitoramento de ruído proporciona a coleta ...(fazer junto com o pessoal)é um s composto por 2 ambientes.
* Estação de monitoramento
* Servidor para armazenar e exibir os dados


2. ## 🌐 Diagrama de Componentes — Ambientes Industrial e On-Premises



```mermaid
graph LR
    %% =======================
    %% AMBIENTE 1: COMPUTADOR INDUSTRIAL
    %% =======================
    subgraph PC Industrial

        LV[LabView]
        FileBin[(file.bin)]
        MsgBin[(mensagem.bin)]
        PubApp[C# - Publisher]

        %% Fluxo principal
        LV -->|Escreve| FileBin
        LV -->|Escreve| MsgBin
        FileBin -->|Leitura| PubApp
        MsgBin -->|Leitura| PubApp

        %% Isolamento das configuracoes
        subgraph -
            CfgSono[C# - Config Sonometro]
            CfgVaisala[Python - Config Vaisala]
        end

        %% Execucoes auxiliares
        LV -->|Executa| CfgSono
        LV -->|Executa| CfgVaisala
        CfgSono -->|XML| LV
    end

    %% =======================
    %% AMBIENTE 2: ON-PREMISES
    %% =======================
    subgraph OnPrem [Ambiente dB - On-Premises]
        Backend[C# - Backend]
        NanoMQ[(NanoMQ - Broker MQTT)]
        DB[(SGBD PostgreSQL)]
        Site[Website]

        %% Comunicacao entre Publisher e Backend
        PubApp -->|HTTPS| Backend

        %% MQTT Publish/Subscribe
        PubApp -->|MQTT-PUB| NanoMQ
        Backend -->|MQTT-SUB| NanoMQ

        %% Conexao com Banco de Dados
        Backend -->|JDBC| DB

        %% Comunicacao Website <-> Backend
        Site <--> |WebSocket| Backend
    end
```  

3. ## 💡 Descrição dos componentes
Labview
mensagem.bin
file.bin
C# - Publisher
C# - Config Sonometro
Python - Config Vaisala
C# - Backend
NanoMQ - Broker MQTT
SGBD PostgreSQL
Website
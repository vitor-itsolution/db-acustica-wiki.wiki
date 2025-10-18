

A solução de monitoramento de ruído tem como objetivo coletar, processar e armazenar dados de medições sonoras obtidas em campo, garantindo que os valores capturados pelos sensores sejam transmitidos de forma confiável para o servidor central.

A arquitetura é composta por dois ambientes principais:

🏭 Estação de Monitoramento (Computador Industrial): responsável pela aquisição dos dados, execução das aplicações locais e comunicação com os sensores e instrumentos de medição.

🏢 Servidor On-Premises: responsável por receber, armazenar e disponibilizar os dados coletados para visualização via website e integração com outros sistemas.


1. ## 🌐 Diagrama de Componentes — Ambientes Industrial e On-Premises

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

<h2 data-start="2610" data-end="2644">💡 2. Descrição dos Componentes</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Componente | Descrição
-- | --
LabView | Plataforma de programação gráfica usada para aquisição e controle dos dispositivos de medição. Responsável por coletar dados e executar aplicações auxiliares.
mensagem.bin | Arquivo binário gerado pelo LabView contendo os objetos de medições (valores sonoros e metadados) a serem enviados ao servidor.
file.bin | Arquivo binário gerado pelo LabView com os diretórios e referências das gravações associadas às medições.
C# - Publisher | Aplicação responsável por ler os arquivos binários, realizar transformação dos dados (parse e normalização) e enviar as informações ao servidor via HTTPS e MQTT.
C# - Config Sonometro | Aplicação responsável por configurar o Sonômetro, enviar comandos de calibração e gerar um XML com as leituras do equipamento.
Python - Config Vaisala | Aplicação responsável pela configuração e calibração do dispositivo Vaisala, utilizado para medir variáveis ambientais como temperatura, umidade e pressão.
C# - Backend | Serviço backend hospedado no servidor on-premises que recebe e processa os dados enviados pelo Publisher, armazena-os no banco de dados e expõe endpoints e WebSockets para o website.
NanoMQ - Broker MQTT | Serviço de mensageria MQTT responsável por encaminhar eventos entre o Publisher e o Backend, garantindo desacoplamento e resiliência nas comunicações.
SGBD PostgreSQL | Banco de dados relacional utilizado para armazenar os valores de medição, metadados e histórico de comunicação.
Website | Aplicação web utilizada para visualização em tempo real e análise histórica das medições coletadas.

</div></div>


<html><head></head><body>
Componente | Descrição
-- | --
LabView | Plataforma de programação gráfica usada para aquisição e controle dos dispositivos de medição. Responsável por coletar dados e executar aplicações auxiliares.
mensagem.bin | Arquivo binário gerado pelo LabView contendo os objetos de medições (valores sonoros e metadados) a serem enviados ao servidor.
file.bin | Arquivo binário gerado pelo LabView com os diretórios e referências das gravações associadas às medições.
C# - Publisher | Aplicação responsável por ler os arquivos binários, realizar transformação dos dados (parse e normalização) e enviar as informações ao servidor via HTTPS e MQTT.
C# - Config Sonometro | Aplicação responsável por configurar o Sonômetro, enviar comandos de calibração e gerar um XML com as leituras do equipamento.
Python - Config Vaisala | Aplicação responsável pela configuração e calibração do dispositivo Vaisala, utilizado para medir variáveis ambientais como temperatura, umidade e pressão.
C# - Backend | Serviço backend hospedado no servidor on-premises que recebe e processa os dados enviados pelo Publisher, armazena-os no banco de dados e expõe endpoints e WebSockets para o website.
NanoMQ - Broker MQTT | Serviço de mensageria MQTT responsável por encaminhar eventos entre o Publisher e o Backend, garantindo desacoplamento e resiliência nas comunicações.
SGBD PostgreSQL | Banco de dados relacional utilizado para armazenar os valores de medição, metadados e histórico de comunicação.
Website | Aplicação web utilizada para visualização em tempo real e análise histórica das medições coletadas.

</body></html>

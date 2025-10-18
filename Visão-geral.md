1. Contexto
A solução de monitoramento de ruído proporciona a coleta ...(fazer junto com o pessoal)é um s composto por 2 ambientes.
* Estação de monitoramento
* Servidor para armazenar e exibir os dados

2. Big picture
<img width="1494" height="688" alt="image" src="https://github.com/user-attachments/assets/22bcb36d-5634-42be-9f65-e744e883118a" />


3. Componentes


graph TD
    A[Aplicação Web] -->|JDBC| B[(Banco de Dados)]
    A -->|REST API| C[Serviço Backend]
    C -->|Mensageria| D[(Fila / Broker)]
    C -->|Cache| E[(Redis)]
    C -->|Logs| F[(Datadog / ELK)]
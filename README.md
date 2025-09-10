# API .NET Core com Paginação

Este projeto é uma API RESTful desenvolvida com **.NET Core**, que implementa a funcionalidade de **paginaçao** para lidar com grandes conjuntos de dados e facilitar o consumo eficiente dos recursos da API.

## Descrição

Esta API permite a consulta de dados com suporte a **paginação**, garantindo que os consumidores da API possam obter os dados em partes menores, facilitando a navegação e melhorando o desempenho. A paginação é útil principalmente quando o número de itens retornados pode ser muito grande, oferecendo a possibilidade de obter apenas uma "página" dos resultados por vez.

### Características do Projeto

- **.NET Core**: A API foi construída utilizando o framework **.NET Core**, conhecido por sua performance e flexibilidade.
- **Paginação**: Implementação de paginação nos endpoints, permitindo que o cliente controle a quantidade de resultados retornados.
- **RESTful**: A API segue os princípios REST para promover uma comunicação simples e escalável entre sistemas.
- **Swagger**: Documentação interativa para facilitar a exploração da API.

## Estrutura do Projeto

- **Controllers**: Controladores responsáveis por gerenciar as requisições HTTP e retornar respostas paginadas.
- **Models**: Contém as entidades de dados da aplicação.
- **DTOs** (Data Transfer Objects): Usados para transferir dados entre o cliente e o servidor.
- **Services**: Lógica de negócios da aplicação, incluindo a implementação de filtros e paginação.

## Como Rodar o Projeto

### Pré-requisitos

- [Microsoft .NET SDK](https://dotnet.microsoft.com/download) (versão recomendada: 6.0 ou superior)
- [Visual Studio](https://visualstudio.microsoft.com/) ou qualquer outro editor de sua preferência.

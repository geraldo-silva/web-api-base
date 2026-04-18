# DIO - Trilha .NET - Nuvem com Microsoft Azure
www.dio.me

## Desafio de projeto
Para este desafio, você precisará usar seus conhecimentos adquiridos no módulo de Nuvem com Microsoft Azure, da trilha .NET da DIO.

## Contexto
Você precisa construir um sistema de RH, onde para essa versão inicial do sistema o usuário poderá cadastrar os funcionários de uma empresa. 

Essa cadastro precisa precisa ter um CRUD, ou seja, deverá permitir obter os registros, criar, salvar e deletar esses registros. A sua aplicação também precisa armazenar logs de toda e qualquer alteração que venha a ocorrer com um funcionário.

## Premissas
A sua aplicação deverá ser do tipo Web API, Azure Functions ou MVC, fique a vontade para implementar a solução que achar mais adequado.

A sua aplicação deverá ser implantada no Microsoft Azure, utilizando o App Service para a API, SQL Database para o banco relacional e Azure Table para armazenar os logs.

A sua aplicação deverá armazenar os logs de todas as alterações que venha a acontecer com o funcionário. Os logs deverão serem armazenados em uma Azure Table.

A sua classe principal, a classe Funcionario e a FuncionarioLog, deve ser a seguinte:

![Diagrama da classe Funcionario](Imagens/diagrama_classe.png)

A classe FuncionarioLog é filha da classe Funcionario, pois o log terá as mesmas informações da Funcionario.

Não se esqueça de gerar a sua migration para atualização no banco de dados.

## Métodos esperados
É esperado que você crie o seus métodos conforme a seguir:


**Swagger**


![Métodos Swagger](Imagens/swagger.png)


**Endpoints**


| Verbo  | Endpoint                | Parâmetro | Body               |
|--------|-------------------------|-----------|--------------------|
| GET    | /Funcionario/{id}       | id        | N/A                |
| PUT    | /Funcionario/{id}       | id        | Schema Funcionario |
| DELETE | /Funcionario/{id}       | id        | N/A                |
| POST   | /Funcionario            | N/A       | Schema Funcionario |

Esse é o schema (model) de Funcionario, utilizado para passar para os métodos que exigirem:

```json
{
  "nome": "Nome funcionario",
  "endereco": "Rua 1234",
  "ramal": "1234",
  "emailProfissional": "email@email.com",
  "departamento": "TI",
  "salario": 1000,
  "dataAdmissao": "2022-06-23T02:58:36.345Z"
}
```

## Ambiente
Este é um diagrama do ambiente que deverá ser montado no Microsoft Azure, utilizando o App Service para a API, SQL Database para o banco relacional e Azure Table para armazenar os logs.

![Diagrama da classe Funcionario](Imagens/diagrama_api.png)


## Solução
AlrO projeto foi concluído seguindo as premissas de arquitetura em nuvem e boas práticas de desenvolvimento .NET. Abaixo estão os detalhes das implementações realizadas:

### 1. Persistência de Dados (SQL Server)
- **CRUD Completo:** Implementação dos métodos `ObterPorId`, `Criar`, `Atualizar` e `Deletar` no `FuncionarioController`.
- **Entity Framework Core:** Utilização do `RHContext` para operações síncronas de banco de dados.
- **Mapeamento:** No método de atualização (`PUT`), foi garantido o mapeamento de todos os campos (Nome, Endereço, Ramal, Email, Departamento, Salário e Data de Admissão) para evitar perda de dados.

### 2. Logs de Auditoria (Azure Table Storage)
- **Integração NoSQL:** Configuração do `TableClient` para conexão com o Azure Storage Account.
- **Fluxo de Auditoria:** Cada operação de escrita (POST, PUT, DELETE) gera automaticamente um registro na tabela `FuncionarioLog`.
- **Estrutura do Log:** 
    - **PartitionKey:** Definida como o `Departamento` do funcionário para otimizar consultas por setor.
    - **RowKey:** Gerada via `Guid.NewGuid()` para garantir unicidade.
    - **Tipo de Ação:** Identificação clara se o log refere-se a uma *Inclusão*, *Atualização* ou *Remoção*.

### 3. Configuração e Nuvem
- **Connection Strings:** Configuração centralizada via `IConfiguration` para as chaves `SAConnectionString` (Storage Account) e `AzureTableName`.
- **Resiliência:** Implementação do método `CreateIfNotExists()` no acesso às tabelas para garantir que a infraestrutura de log esteja disponível na primeira execução.

## Como Executar
1. Configure as strings de conexão no `appsettings.json`.
2. Execute o comando `dotnet ef database update` para criar o banco SQL.
3. Inicie a API e utilize o Swagger para realizar os testes das rotas.

## Tecnologias Utilizadas
- .NET 6/7 (ASP.NET Core)
- Entity Framework Core
- Azure App Service
- Azure SQL Database
- Azure Table Storage
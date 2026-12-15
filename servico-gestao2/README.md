# ServicoGestao

Serviço principal do [Sistema de Controle de Planos de Operadora v2.0](../README.md): cadastro de clientes, planos e assinaturas, e registro de pagamentos. Segue a Arquitetura Limpa de Robert C. Martin, com princípios SOLID e padrões de projeto.

> 🎓 Projeto acadêmico — PUCRS. Instruções de execução de todos os serviços (inclusive via Docker Compose) estão no [README principal](../README.md).

## Executando apenas este serviço

```bash
cp .env.example .env   # ajuste as credenciais do PostgreSQL
npm install
npm run db:migrate
npm start              # http://localhost:3000
```

## Endpoints

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET  | `/gerenciaplanos/clients` | Lista clientes |
| POST | `/gerenciaplanos/clients` | Cadastra cliente |
| PUT  | `/gerenciaplanos/clients/:id` | Atualiza cliente |
| GET  | `/gerenciaplanos/plans` | Lista planos |
| POST | `/gerenciaplanos/plans` | Cadastra plano |
| PUT  | `/gerenciaplanos/plans/:id/cost` | Atualiza o custo mensal de um plano |
| POST | `/gerenciaplanos/subscriptions` | Cria assinatura |
| GET  | `/gerenciaplanos/subscriptions/client/:codCli` | Assinaturas de um cliente |
| GET  | `/gerenciaplanos/subscriptions/plan/:codPlano` | Assinantes de um plano |
| POST | `/gerenciaplanos/pagamentos` | Registra pagamento |

A descrição detalhada do diagrama UML está em [`uml_description.md`](uml_description.md) e a coleção Postman em [`template.postman_collection.json`](template.postman_collection.json).

## Design Arquitetural

### Arquitetura Limpa

O projeto segue a Arquitetura Limpa (Clean Architecture), um padrão que organiza o código em camadas concêntricas. O princípio fundamental é a **Regra de Dependência**: dependências de código-fonte devem sempre apontar para dentro. As camadas internas (políticas de negócio) não devem ter conhecimento sobre as camadas externas (mecanismos como UI ou bancos de dados).

  * **Entidades (Domain Layer):** O círculo mais interno. Contém as regras de negócio de alto nível e as entidades do sistema. São objetos puros de negócio, independentes de frameworks ou bancos de dados. Inclui `Client`, `Plan`, `Subscription` e `Payment`. Define interfaces (ou "ports") para comunicação com camadas externas, como `IClientRepository`.
  * **Casos de Uso (Application Layer):** Contém as regras de negócio específicas da aplicação. Orquestra o fluxo de dados para e das Entidades. Define o que a aplicação faz, mas não como. Ex: `RegisterClientUseCase`. Depende apenas da camada de Domínio.
  * **Adaptadores (Infrastructure Layer):** Camada de adaptação. Converte dados entre o formato das camadas internas e o formato de agentes externos (banco de dados, web). Inclui implementações concretas de repositórios (e.g., `ClientRepositoryPg` usando Sequelize), modelos ORM, controladores web e roteadores. Depende das camadas de Aplicação e Domínio.
  * **Frameworks & Drivers (Presentation Layer):** A camada mais externa. Contém frameworks e ferramentas (Express.js, PostgreSQL). É aqui que as dependências são "ligadas" (composition root, e.g., `main.js`). Depende da camada de Infraestrutura.

### Estrutura de classes (descrição conceitual)

Embora não seja um diagrama visual, a estrutura de classes e pacotes do sistema segue o design abaixo:

**Pacotes:**

  * **`Domain`**:

      * **Entidades**: `Client`, `Plan`, `Subscription`, `Payment`.
          * `Client`: `id`, `name`, `email`.
          * `Plan`: `codigo` (id), `nome`, `custoMensal`, `data` (última modificação), `descricao`.
          * `Subscription`: `codigo` (id), `codPlano`, `codCli`, `inicioFidelidade`, `fimFidelidade`, `dataUltimoPagamento`, `custoFinal`, `descricao`.
          * `Payment`: `codigo` (id), `codAss`, `valorPago`, `dataPagamento`.
      * **Interfaces de Repositório**: `IClientRepository`, `IPlanRepository`, `ISubscriptionRepository`, `IPaymentRepository`. Estas definem contratos para persistência de dados.
      * **Interfaces de Serviços de Domínio**: `ISubscriptionDomainService`. Encapsula regras de negócio complexas que podem envolver múltiplas entidades.

  * **`Application`**:

      * **Casos de Uso**: `RegisterClientUseCase`, `ListClientsUseCase`, `RegisterPlanUseCase`, `ListPlansUseCase`, `CreateSubscriptionUseCase`, `ListClientSubscriptionsUseCase`, `ListPlanSubscribersUseCase`, `RegisterPaymentUseCase`. Cada um representa uma funcionalidade específica da aplicação.

  * **`Infrastructure`**:

      * **`database`**:
          * `models`: `ClientModel`, `PlanModel`, `SubscriptionModel`, `PaymentModel` (modelos Sequelize para mapeamento ORM).
          * `repositories`: `ClientRepositoryPg`, `PlanRepositoryPg`, `SubscriptionRepositoryPg`, `PaymentRepositoryPg` (implementações concretas das interfaces de repositório).
      * **`services`**: `SubscriptionDomainService` (implementação concreta de `ISubscriptionDomainService`).
      * **`web`**:
          * `controllers`: `ClientController`, `PlanController`, `SubscriptionController`, `PaymentController` (recebem requisições HTTP e chamam os casos de uso).
          * `routes`: `AppRouter` (define os endpoints da API).

**Relacionamentos:**

  * **Dependência (Inward):** As camadas internas são independentes das externas. Por exemplo, `RegisterClientUseCase` (Aplicação) depende de `IClientRepository` (Domínio), não de `ClientRepositoryPg` (Infraestrutura). `ClientController` (Infraestrutura) depende de `RegisterClientUseCase` (Aplicação).
  * **Implementação:** As classes de repositório em `Infrastructure` implementam as interfaces definidas em `Domain`.

### Princípios SOLID

O código é estruturado para aderir aos princípios SOLID:

  * **Single Responsibility Principle (SRP):** Cada classe tem uma única responsabilidade clara.
      * Exemplo: A entidade `Client` lida apenas com dados e validações de cliente [src/domain/entities/Client.js]. `ClientRepositoryPg` é responsável exclusivamente pela persistência de dados de cliente [src/infrastructure/database/repositories/ClientRepositoryPg.js]. `RegisterClientUseCase` encapsula a lógica de negócio para registrar um cliente [src/application/use-cases/RegisterClientUseCase.js].
  * **Open/Closed Principle (OCP):** Entidades de software devem ser abertas para extensão, mas fechadas para modificação.
      * Exemplo: Para adicionar uma nova funcionalidade (e.g., um novo tipo de listagem de assinaturas), um novo caso de uso (`ListExpiredSubscriptionsUseCase`) pode ser criado sem modificar os casos de uso ou entidades existentes.
  * **Liskov Substitution Principle (LSP):** Objetos de um supertipo devem poder ser substituídos por objetos de um subtipo sem quebrar o sistema.
      * Exemplo: Qualquer classe que dependa de `IClientRepository` [src/domain/repositories/IClientRepository.js] pode receber `ClientRepositoryPg` [src/infrastructure/database/repositories/ClientRepositoryPg.js] ou uma futura implementação (e.g., `ClientRepositoryInMemory`) sem quebrar a funcionalidade.
  * **Interface Segregation Principle (ISP):** Clientes não devem ser forçados a depender de interfaces que não usam.
      * Exemplo: Em vez de uma única interface `IRepository` genérica, existem interfaces específicas como `IClientRepository`, `IPlanRepository`, `ISubscriptionRepository` [src/domain/repositories/], cada uma com métodos relevantes para sua respectiva entidade.
  * **Dependency Inversion Principle (DIP):** Módulos de alto nível não devem depender de módulos de baixo nível; ambos devem depender de abstrações. Abstrações não devem depender de detalhes; detalhes devem depender de abstrações.
      * Exemplo: `RegisterClientUseCase` (módulo de alto nível) depende da interface `IClientRepository` (abstração), não da implementação concreta `ClientRepositoryPg` (módulo de baixo nível) [src/application/use-cases/RegisterClientUseCase.js]. A injeção de dependência em `main.js` [src/main.js] garante que as implementações concretas sejam fornecidas em tempo de execução.

### Padrões de Projeto Utilizados

  * **Repository Pattern:** Desacopla a lógica de negócio da lógica de acesso a dados. Interfaces são definidas na camada de Domínio, e implementações concretas na camada de Infraestrutura [src/domain/repositories/, src/infrastructure/database/repositories/].
  * **Use Case / Interactor Pattern:** Cada caso de uso é uma classe separada que encapsula uma funcionalidade específica da aplicação [src/application/use-cases/]. Isso garante a SRP para a lógica de aplicação.
  * **Dependency Injection (DI):** As dependências são fornecidas aos objetos em vez de serem criadas internamente. Isso promove o baixo acoplamento e facilita os testes unitários. A injeção de dependência é evidente na construção dos objetos em `src/main.js`.
  * **Observer Pattern:** Embora a implementação completa de eventos assíncronos seja para a Fase 2, o endpoint `POST /registrarpagamento` do `ServicoGestao` está preparado para atuar como um publicador de eventos de pagamento. O `ServicoGestao` também observará eventos de pagamento para atualizar a validade da assinatura.

## Tecnologias

  * **Node.js**: Ambiente de execução JavaScript.
  * **Express.js**: Framework web minimalista para Node.js.
  * **PostgreSQL**: Sistema de Gerenciamento de Banco de Dados Relacional (SGBDR).
  * **Sequelize ORM**: Mapeador Objeto-Relacional para Node.js, facilitando a interação com PostgreSQL.
  * **Dotenv**: Módulo para carregar variáveis de ambiente de um arquivo `.env`.

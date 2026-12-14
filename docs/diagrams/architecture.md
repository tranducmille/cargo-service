# cargo-service architecture diagrams

These diagrams were generated from the source code as of 2026-12-13. They show the code as it currently stands, including known wiring gaps (see "Known gaps" in [CLAUDE.md](../../CLAUDE.md)). Dashed edges and labels ending in `?` mark wiring that is broken today.

- [1. Class diagram: persistence layer](#1-class-diagram-persistence-layer)
- [2. Class diagram: API layer](#2-class-diagram-api-layer)
- [3. Flowchart: request flow](#3-flowchart-request-flow)
- [4. Flowchart: build and run pipeline](#4-flowchart-build-and-run-pipeline)

## 1. Class diagram: persistence layer

Package `com.cargo.db`: entity → DAO → service.

```mermaid
classDiagram
    direction TB

    class BaseDomain {
        <<abstract>>
        -Boolean entityStatus
        -Integer createdBy
        -Date createdDate
        -Integer lastUpdatedBy
        -Date lastUpdatedDate
    }
    class DBCustomer {
        -Integer customerId
        -String name
        -String fullAddress
        -String phoneNumber
        -String emailAddress
    }
    class BaseDAO~T,ID~ {
        <<abstract>>
        #SessionFactory sessionFactory
        +getBaseClass() Class
        +save(T) ID
        +saveOrUpdate(T) T
        +update(T) void
        +delete(T) void
        +delete(ID) boolean
        +findById(ID) T
        +findByCriteria(Criterion) List~T~
        +findByCriteria(String, Object) List~T~
        +findAll() List~T~
    }
    class BaseService~T,D~ {
        <<empty>>
    }
    class CustomerDAO {
        <<interface>>
        +getCustomerList() List~DBCustomer~
        +getCustomerList(String isbn) List~DBCustomer~
        +getCustomer(int) DBCustomer
        +deleteCustomer(int) void
        +addCustomer(DBCustomer) void
        +updateCustomer(DBCustomer) void
    }
    class CustomerDAOImpl {
        <<Repository>>
    }
    class CustomerService {
        <<interface>>
        +getCustomerList() List~DBCustomer~
        +getCustomerList(String isbn) List~DBCustomer~
        +getCustomer(int) DBCustomer
        +deleteCustomer(int) void
        +addCustomer(DBCustomer) void
        +update(DBCustomer) void
    }
    class CustomerServiceImpl {
        <<Service>>
        ~CustomerDAO customerDAO
    }

    DBCustomer --|> BaseDomain
    CustomerDAOImpl --|> BaseDAO : T=DBCustomer, ID=Number
    CustomerDAOImpl ..|> CustomerDAO
    CustomerServiceImpl --|> BaseService : T=DBCustomer, D=BaseDAO
    CustomerServiceImpl ..|> CustomerService
    CustomerServiceImpl --> CustomerDAO : autowired
    BaseDAO ..> BaseDomain : T bound
    CustomerDAO ..> DBCustomer
    CustomerService ..> DBCustomer
```

Notes:
- `DBCustomer` is currently the only entity. `BaseService` is an empty class.
- `BaseDAO.sessionFactory` is package-private in the source. It is drawn as `#` for readability.
- `getCustomerList(String isbn)` filters on an `isbn` field that `DBCustomer` does not have.

## 2. Class diagram: API layer

Package `com.cargo.resource`. Classes in `generated_gen` are regenerated on every build. Classes in `generated_main_hand_edited` hold the hand-written endpoint logic.

```mermaid
classDiagram
    direction TB

    namespace generated_gen {
        class CustomerApi {
            <<resource>>
            -CustomerApiService delegate
            +createCustomer(SuccessResponse, SecurityContext) Response
            +deleteCustomerById(Long, SecurityContext) Response
            +getAllCustomers(SecurityContext) Response
            +getCustomerById(Long, SecurityContext) Response
        }
        class CustomerApiService {
            <<abstract>>
            +createCustomer(SuccessResponse, SecurityContext) Response
            +deleteCustomerById(Long, SecurityContext) Response
            +getAllCustomers(SecurityContext) Response
            +getCustomerById(Long, SecurityContext) Response
        }
        class UserApi {
            <<resource>>
            -UserApiService delegate
        }
        class UserApiService {
            <<abstract>>
            +createUser(User, SecurityContext) Response
            +getAllUsers(SecurityContext) Response
            +loginUser(String, String, SecurityContext) Response
            +logoutUser(SecurityContext) Response
        }
        class ApiResponseMessage
        class NotFoundException
    }

    namespace generated_main_hand_edited {
        class CustomerApiServiceImpl {
            ~CustomerService customerService
        }
        class UserApiServiceImpl {
            <<stubs only>>
        }
        class CustomerApiServiceFactory {
            -CustomerApiService service$
            +getCustomerApi()$ CustomerApiService
        }
        class UserApiServiceFactory {
            -UserApiService service$
            +getUserApi()$ UserApiService
        }
    }

    class CustomerService {
        <<interface>>
    }
    class DBCustomer

    CustomerApiServiceImpl --|> CustomerApiService
    UserApiServiceImpl --|> UserApiService
    CustomerApi --> CustomerApiService : delegate
    UserApi --> UserApiService : delegate
    CustomerApi ..> CustomerApiServiceFactory : getCustomerApi
    UserApi ..> UserApiServiceFactory : getUserApi
    CustomerApiServiceFactory ..> CustomerApiServiceImpl : creates with new
    UserApiServiceFactory ..> UserApiServiceImpl : creates with new
    CustomerApiServiceImpl --> CustomerService : autowired, null today
    CustomerApiServiceImpl ..> DBCustomer : returns entity
    CustomerApiServiceImpl ..> ApiResponseMessage
    UserApiServiceImpl ..> ApiResponseMessage
    CustomerApiService ..> NotFoundException : throws
    UserApiService ..> NotFoundException : throws
```

Notes:
- The two class diagrams connect through `CustomerService` and `DBCustomer`.
- The factories create the impls with `new`, so Spring never injects `customerService` (it is null today).
- `CustomerApiServiceImpl` returns the `DBCustomer` entity directly. No `Customer` DTO mapping exists yet.
- `UserApi` is assumed to mirror `CustomerApi`.
- DTOs, `Bootstrap`, `ApiOriginFilter` and the utility classes are omitted.

## 3. Flowchart: request flow

The end-to-end path of `GET /api/customer/displayAll` and `POST /api/customer/{id}`.

```mermaid
flowchart TD
  client["HTTP client"]

  subgraph web["Web / Jersey"]
    cors["ApiOriginFilter: adds CORS headers, url-pattern /*"]
    jersey["Jersey ServletContainer, url-pattern /api/*"]
    route{"Path and method match in CustomerApi?"}
    api["CustomerApi resource, @Path /customer"]
    fac["CustomerApiServiceFactory.getCustomerApi(): static singleton"]
  end

  subgraph impl["API impl (generated/src/main)"]
    implc["CustomerApiServiceImpl"]
    op{"Which operation?"}
    stub["createCustomer / deleteCustomerById: stub, returns 200 'magic!'"]
    all["getAllCustomers: customers = empty ArrayList"]
    byid["getCustomerById: calls getCustomer(id.intValue())"]
    wired{"customerService injected? @Autowired"}
    npe["NullPointerException caught by catch(Exception), printStackTrace"]
    ok200["Response.ok().entity(list or customer or null), always HTTP 200"]
  end

  subgraph svc["Service (com.cargo.db.service)"]
    csvc["CustomerServiceImpl, @Service and @Transactional"]
  end

  subgraph daoL["DAO / Hibernate (com.cargo.db.repository, base)"]
    cdao["CustomerDAOImpl, @Repository and @Transactional"]
    bdao["BaseDAO: findAll() / findById(id)"]
    tx["session.getTransaction().begin()"]
    q{"Query succeeds?"}
    commit["transaction.commit()"]
    rb["transaction.rollback(), rethrow Exception"]
    sf["SessionFactory.getCurrentSession(), thread context"]
  end

  subgraph dbL["Database"]
    mysql[("MySQL cargo_db")]
  end

  client --> cors --> jersey --> route
  route -->|no| nf["Jersey 404 or 405"]
  route -->|yes| api
  api -->|"delegate = factory.getCustomerApi()"| fac
  fac --> implc --> op
  op -->|"POST /customer, DELETE /customer/{id}"| stub
  op -->|"GET /customer/displayAll"| all
  op -->|"POST /customer/{id}"| byid
  all --> wired
  byid --> wired
  wired -->|"yes"| csvc
  wired -.->|"null today: impl built with new, not Spring-managed?"| npe
  csvc -->|"getCustomerList() / getCustomer(id)"| cdao
  cdao -->|"findAll() / findById(id)"| bdao
  bdao --> tx --> sf --> mysql
  mysql --> q
  q -->|yes| commit
  q -->|no| rb
  commit -->|"List or DBCustomer or null"| ok200
  rb -->|"exception propagates up"| npe
  npe -->|"swallowed: empty list or null entity"| ok200
  stub --> ok200
  ok200 -->|"JSON body"| cors
  cors -->|"HTTP 200"| client
  nf --> client
```

Notes:
- `cargo.yaml` declares `/customer/{id}` (get by id) as `POST`, not `GET`.
- Today the dashed path is what actually happens. `customerService` is null, so a NullPointerException is thrown, swallowed, and the client receives HTTP 200 with an empty list or no body.
- The Jersey and impl layers are drawn as they would run once `generated/` is compiled into the WAR. Today it isn't.
- `Bootstrap`, `UserApi` and the Spring context config are omitted.

## 4. Flowchart: build and run pipeline

```mermaid
flowchart LR
  yaml["src/main/resources/cargo.yaml"]
  plugin["swagger-codegen-maven-plugin: jaxrs, interfaceOnly"]
  gen["generated/src/gen/java: model, resource (regenerated)"]
  stubs["generated/src/main/java: impl, factories (hand-edited)"]
  srcs["src/main/java: com.cargo.db, handler"]
  compile["maven compile: sourceDirectory = src/main/java only"]
  war["WAR"]
  jetty["mvn jetty:run on :8002, Jersey at /api/* (conf/jetty/webdefault.xml missing?)"]

  yaml --> plugin --> gen
  plugin --> stubs
  srcs --> compile
  gen -.->|"not a source root, not compiled?"| compile
  stubs -.->|"not a source root, not compiled?"| compile
  compile --> war --> jetty
```

Notes:
- Code under `generated/` is not a Maven source root, so it is not compiled into the WAR.
- `generated/.swagger-codegen-ignore` does not yet protect the hand-edited `impl/` and `factories/` classes from being overwritten on rebuild.

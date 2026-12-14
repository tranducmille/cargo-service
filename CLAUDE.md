# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

`cargo-service` is a REST service for a cargo management system, built with Swagger 2.0 (codegen + swagger-core) + Jersey 2 (JAX-RS 2.0) + Spring 4 XML config + Hibernate 4 + MySQL, packaged as a WAR with Maven. It is an early-stage/learning project: most API endpoints are still codegen stubs and there are no tests.

## Commands

```bash
mvn clean package            # build the WAR; also runs swagger-codegen (regenerates generated/)
mvn jetty:run                # run on http://localhost:8002 (context path /, Jersey at /api/*)
mvn verify                   # failsafe integration-test phase; starts/stops Jetty around it (no tests exist yet)
mvn -Dit.test=SomeIT verify  # run a single integration test once tests exist (unit: mvn -Dtest=SomeTest test)
```

Runtime needs a local MySQL database `cargo_db` on `localhost:3306` (user/pass `root`/`root`, set in `src/main/webapp/WEB-INF/spring/cargo-service-context.xml`). Hibernate runs with `hbm2ddl.auto=update`, so schema is derived from entities.

## Architecture

### API-first code generation
- The API contract is `src/main/resources/cargo.yaml` (Swagger 2.0; tags `customer`, `receipt`, `user`). `src/main/java/swagger.json` is an older JSON form of the spec.
- `swagger-codegen-maven-plugin` (language `jaxrs`, `interfaceOnly`) generates into **`generated/`** at the repo root, not into `src/`:
  - `generated/src/gen/java/com/cargo/model` — DTOs (`Customer`, `Receipt`, `User`, ...). Regenerated every build; do not hand-edit.
  - `generated/src/gen/java/com/cargo/resource` — JAX-RS resources (`CustomerApi`, `UserApi`) that delegate to abstract `*ApiService` classes. Regenerated every build.
  - `generated/src/main/java/com/cargo/resource/{impl,factories}` — `*ApiServiceImpl` stubs ("do some magic!") where endpoint logic goes, plus factories that instantiate them. These are hand-edited; protect them via `generated/.swagger-codegen-ignore` before relying on `skipOverwrite`.
- To add/change an endpoint: edit `cargo.yaml`, rebuild, then implement the method in the corresponding `*ApiServiceImpl`.

### Persistence layer (`src/main/java/com/cargo/db`)
Entity → DAO → Service, wired by Spring annotation scanning of `com.cargo.db.*`:
- `base/BaseDomain` — audit fields (`entityStatus`, `createdBy/Date`, `lastUpdatedBy/Date`) all entities extend.
- `base/BaseDAO<T, ID>` — generic Hibernate CRUD (`save`, `saveOrUpdate`, `update`, `delete`, `findById`, `findByCriteria`, `findAll`). The entity class is resolved by reflection from the generic superclass, and each method manually begins/commits/rolls back a transaction on `getCurrentSession()` (session context is `thread`).
- `entity/DB*` — Hibernate entities (e.g. `DBCustomer`), named with a `DB` prefix to avoid clashing with generated `com.cargo.model` DTOs. Map between the two in the `*ApiServiceImpl` layer.
- `repository/*DAO` + `*DAOImpl` (extends `BaseDAO`, `@Repository`) and `service/*Service` + `*ServiceImpl` (`@Service`), injected with `@Autowired`.

### Web wiring (`src/main/webapp/WEB-INF/web.xml`)
- Jersey `ServletContainer` at `/api/*`, scanning `com.cargo.resource` and swagger listing packages.
- `com.cargo.handler.Bootstrap` servlet sets Swagger `Info` metadata at startup; `DefaultJaxrsConfig` exposes the Swagger listing.
- `ApiOriginFilter` (generated) adds CORS headers on `/*`.

## Known gaps in the build/wiring

These are pre-existing issues worth knowing before debugging "why doesn't X work":
- The root `pom.xml` `sourceDirectory` is only `src/main/java`, so code under `generated/` is **not compiled into the WAR**, yet `web.xml` and the impl classes depend on it (`com.cargo.resource.*`). Adding `generated/src/gen/java` and `generated/src/main/java` as source roots (e.g. `build-helper-maven-plugin`) is required for a working app.
- Spring is never bootstrapped: `contextConfigLocation` is nested inside the Jersey `<servlet>` (invalid placement) and there is no `ContextLoaderListener` or jersey-spring bridge, so `@Autowired` in `*ApiServiceImpl` will be null.
- `cargo-service-context.xml` sets `packagesToScan` to `com.cargo.entity` (actual package is `com.cargo.db.entity`) and declares `<bean>`s for the `CustomerService`/`CustomerDAO` interfaces, which cannot be instantiated.
- `jetty-maven-plugin` references `conf/jetty/webdefault.xml`, which does not exist.
- `BaseDAO.getPrimaryFieldName` always returns `null`, so `delete(ID)` builds an invalid HQL query.
- `target/` is partially committed (Eclipse m2e artifacts); `.classpath`/`.project`/`.settings` are Eclipse project files.

# Guia prático — Do zero à escalabilidade (Spring Boot + JUnit + Angular)

Este guia é um documento separado com um resumo prático para apoiar um desenvolvimento de software que começa do zero e evolui até preocupações de escalabilidade. Use como checklist e referência rápida. Assuma: Java 17+, Spring Boot 3.x, Maven (ou Gradle), Angular 14+.

## 1) Visão geral (contrato curto)

- Inputs: projeto dividido em `backend/` (Spring Boot) e `frontend/` (Angular). JSON HTTP APIs para comunicação.
- Outputs: APIs REST JSON, frontend Angular consumindo endpoints.
- Sucesso mínimo: projeto que roda localmente, testes unitários passando, e pipeline CI que executa build + testes.

## 2) Etapas principais (do menor para o maior alcance)

### Inicialização do projeto

- Backend: gerar com Spring Initializr (web, jpa, h2, lombok opcional). Exemplo: usar o site https://start.spring.io
- Frontend: `ng new frontend --routing --style=scss`
- Estrutura sugerida: monorepo simples com `backend/` e `frontend/` na raiz.

### Desenvolvimento local e disciplina de código

- Backend: camada Controller → Service → Repository; DTOs para entrada/saída; validação com `@Valid`.
- Testes: JUnit 5 + Mockito para unit tests; `@SpringBootTest` para integração leve.
- Frontend: separação por módulos e services; use `HttpClient` e interceptors para auth/logging.

### Controle de qualidade

- Linting: Checkstyle/SpotBugs para backend; ESLint + Prettier para frontend.
- Formatação e regras de commit: configure pre-commit hooks (husky para frontend, pre-commit ou git hooks para backend).

### CI / CD básico

- CI: pipeline que roda `mvn -DskipTests=false test` e `ng test --watch=false` e builda artefatos.
- CD (opcional no início): automatizar deploy para ambiente de staging (Docker + Kubernetes/Container Apps/App Service).

### Observabilidade e testes de integração avançados

- Logging estruturado (logback/json), métricas (Micrometer), health checks (`/actuator/health`).
- Testes de integração com Testcontainers quando usar Postgres/MySQL localmente.

### Containerização e Infra-as-Code

- Dockerfile para backend e frontend (assets estáticos ou container separado). Exemplo básico:

```dockerfile
# backend/Dockerfile
FROM eclipse-temurin:17-jdk-alpine
COPY target/app.jar /app/app.jar
ENTRYPOINT ["java","-jar","/app/app.jar"]
```

### Performance, caching e scale

- Use cache local (Caffeine) e cache distribuído (Redis) para leituras frequentes.
- Offload de assets para CDN (frontend). Habilitar compressão e cache-control.
- Horizontally scale stateless services; externalizar sessão/estado.

### Arquiteturas para escala

- Start monolito modular; extraia serviços por bounded-context quando necessário.
- Mensageria (Kafka/RabbitMQ) para desacoplar fluxos e aumentar resiliência.
- Padrões: circuit breaker (Resilience4j), bulkhead, retry, backoff.

## 3) Checklist prático por milestone

### MVP (dias/1–2 semanas)

- [ ] `backend` roda com H2 e fornece 2 endpoints mínimos
- [ ] `frontend` roda com `ng serve` e consome os endpoints
- [ ] testes unitários básicos passando

### Produção inicial (1–2 meses)

- [ ] Banco real (Postgres) com migrations (Flyway/Liquibase)
- [ ] Containerização e pipeline CI que gera imagens
- [ ] Monitoramento (logs + métricas) e health checks

### Escalabilidade (3+ meses)

- [ ] Testes de carga (k6/JMeter) e ajustes de GC/heap
- [ ] Redis / cache distribuído configurado
- [ ] Filas assíncronas e jobs desacoplados

## 4) Comandos úteis rápidos

### Backend (Maven)

```pwsh
mvn -f backend/pom.xml clean package
mvn -f backend/pom.xml spring-boot:run
mvn -f backend/pom.xml test
```

### Frontend (Angular)

```pwsh
cd frontend
npm install
ng serve --open
ng test --watch=false
ng build --prod
```

## 5) Riscos e trade-offs (resumo)

- Complexidade X velocidade: extrair microserviços cedo aumenta complexidade operacional; prefira um monolito modular até a necessidade justificar a extração.
- Custos de infra: autoscaling e bancos distribuídos trazem custos; valide com testes de carga e estimativas antes de provisionar em grande escala.
- Segurança: não publique endpoints sem auth; proteja dados sensíveis com vault/KeyVault.

## 6) Próximos passos (quando pedir para gerar código)

Se você pedir, eu posso gerar (patch):

- scaffold mínimo (Maven backend + Angular frontend) com arquivos iniciais e README.
- exemplo de `@RestController` + `Service` + `Repository` + teste JUnit 5 (Mockito) e um componente Angular + service para consumir o endpoint.

---

Fim do guia. Diga "gere o patch scaffold" para que eu gere o scaffold completo, ou "gere snippet endpoint" para apenas o snippet do endpoint + teste.

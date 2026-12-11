# RD Gabinetes (API)

API REST em Java com Quarkus para um e-commerce de gabinetes de computador. É o back-end do projeto da disciplina Tópicos 2, cujo front-end em Angular está em [ecommerce-gabinetes-angular](https://github.com/rafaelsdiniz/ecommerce-gabinetes-angular).

## Sobre

A API cuida do catálogo de gabinetes (com marca, modelo, categoria, fornecedor e imagem), do estoque, dos clientes e seus endereços, do carrinho e dos pedidos e dos pagamentos. As imagens dos produtos ficam em um bucket do MinIO (compatível com S3) e o banco é PostgreSQL. O acesso é controlado por JWT com dois perfis: `ADMIN` e `CLIENTE`.

## Funcionalidades

- Login com JWT (token devolvido no cabeçalho `Authorization`) e senhas com hash PBKDF2
- Perfis `ADMIN` e `CLIENTE` com permissão por rota
- Catálogo público de gabinetes com busca por nome, marca, cor, formato, faixa de preço e categoria, e ordenação por preço ou nome
- Upload, troca e remoção de imagem do gabinete no MinIO
- Cadastro de marcas, modelos, categorias, fornecedores e informações adicionais
- Controle de estoque: entrada, saída, consulta de disponibilidade e lista de estoque baixo
- Clientes com endereços, edição do próprio perfil e troca de senha
- Pedidos com itens, finalização, cancelamento, histórico do cliente e "meus pedidos"
- Status do pedido: pendente, processando, enviado, entregue ou cancelado
- Pagamentos por cartão de crédito, cartão de débito, boleto ou PIX (status pendente, aprovado ou recusado)
- Documentação OpenAPI com Swagger UI
- Testes de integração dos recursos com JUnit 5 e REST Assured
- Dados iniciais em `import.sql`

## Endpoints principais

| Método | Rota | O que faz |
| --- | --- | --- |
| POST | `/auth` | Login; devolve o token no cabeçalho `Authorization` |
| POST | `/clientes` | Cadastro de cliente |
| GET | `/clientes/meu-perfil` | Dados do cliente logado |
| PUT | `/clientes/minha-senha` | Troca a senha do cliente logado |
| GET | `/gabinetes` | Lista os gabinetes (público) |
| GET | `/gabinetes/{id}` | Detalhe de um gabinete (público) |
| GET | `/gabinetes/buscar/nome` | Busca por nome (também `/buscar/marca`, `/buscar/cor`, `/buscar/formato`, `/buscar/preco`) |
| POST | `/gabinetes/criar-com-imagem` | Cria gabinete já com imagem (admin) |
| POST | `/gabinetes/{id}/imagem` | Envia a imagem do gabinete (admin) |
| POST | `/estoques/gabinete/{gabineteId}/adicionar` | Dá entrada no estoque (admin) |
| GET | `/estoques/baixo` | Gabinetes com estoque baixo (admin) |
| POST | `/pedidos` | Cria um pedido |
| POST | `/pedidos/{id}/finalizar` | Finaliza o pedido |
| POST | `/pedidos/{id}/cancelar` | Cancela o pedido |
| GET | `/pedidos/meus-pedidos` | Pedidos do cliente logado |
| PUT | `/pedidos/{id}/status` | Altera o status do pedido (admin) |
| POST | `/pagamentos` | Registra um pagamento (admin) |

Também há CRUD de `/marcas`, `/modelos`, `/categorias`, `/fornecedores`, `/informacoes-adicionais` e `/itens-pedido`. A lista completa fica no Swagger UI, em `/q/swagger-ui`.

## Tecnologias

- Java 21
- Quarkus 3.18 (RESTEasy, Hibernate ORM com Panache, Hibernate Validator, SmallRye JWT, SmallRye OpenAPI)
- PostgreSQL
- MinIO via AWS SDK S3
- JUnit 5 e REST Assured
- Maven (wrapper incluso)

## Como rodar

> **Chaves do JWT:** antes de rodar pela primeira vez, gere o par de chaves de desenvolvimento com `./scripts/gerar-chaves-jwt.sh` (ficam em `keys/`, fora do git). Em produção, aponte `JWT_PRIVATE_KEY_LOCATION` e `JWT_PUBLIC_KEY_LOCATION` para as chaves do servidor.

Pré-requisitos: JDK 21, Docker e um PostgreSQL.

1. Suba o MinIO (console em `http://localhost:9001`):

   ```bash
   docker compose up -d
   ```

2. Tenha um PostgreSQL acessível em `localhost:5433` com um banco chamado `ecommerce_gabinetes` (usuário e senha conforme `src/main/resources/application.properties`). Um exemplo com Docker:

   ```bash
   docker run -d --name gabinetes-db -p 5433:5432 \
     -e POSTGRES_DB=ecommerce_gabinetes -e POSTGRES_PASSWORD=<senha> postgres
   ```

3. Rode a API em modo de desenvolvimento:

   ```bash
   ./mvnw quarkus:dev
   ```

A API sobe em `http://localhost:8080`. As tabelas são criadas pelo Hibernate e o `import.sql` carrega os dados iniciais. O bucket `gabinetes` é criado no MinIO ao iniciar, se ainda não existir.

Para rodar os testes: `./mvnw test`.

## Configuração

As configurações ficam em `src/main/resources/application.properties` e podem ser sobrescritas por variáveis de ambiente no padrão do Quarkus:

| Variável | Para que serve |
| --- | --- |
| `QUARKUS_DATASOURCE_JDBC_URL` | URL JDBC do PostgreSQL |
| `QUARKUS_DATASOURCE_USERNAME` | Usuário do banco |
| `QUARKUS_DATASOURCE_PASSWORD` | Senha do banco |
| `MINIO_URL` | Endereço do MinIO |
| `MINIO_ACCESS_KEY` | Usuário de acesso do MinIO |
| `MINIO_SECRET_KEY` | Senha de acesso do MinIO |
| `MINIO_BUCKET` | Bucket das imagens |

O par de chaves do JWT fica em `src/main/resources/token/` e o CORS está liberado para `http://localhost:4200` (front em Angular).

## Estrutura

```
ecommerce_gabinetes/
├── diagrama/gabinetes.plantuml   # diagrama de classes
├── docker-compose.yml            # MinIO
├── pom.xml
└── src/main/
    ├── java/br/
    │   ├── config/               # configuração e inicialização do MinIO
    │   ├── dto/                  # request e response
    │   ├── model/                # entidades (Gabinete, Cliente, Pedido, Estoque...)
    │   ├── repository/
    │   ├── resource/             # endpoints REST
    │   └── service/              # regras de negócio, JWT, hash, arquivos
    └── resources/
        ├── application.properties
        ├── import.sql
        └── token/                # chaves do JWT
```

## Projetos relacionados

- Front-end (Angular): https://github.com/rafaelsdiniz/ecommerce-gabinetes-angular

---

Desenvolvido por [Rafael Diniz](https://www.rafaeldiniz.dev).

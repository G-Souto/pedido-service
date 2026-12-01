# 📦 pedido-service

Microsserviço de **pedidos** em **Java + Spring Boot**, parte de um estudo de **arquitetura de microsserviços** na FIAP. Ele recebe pedidos de clientes e conversa com os serviços de **catálogo** e de **clientes** via **OpenFeign**.

> 🚧 **Em desenvolvimento** — a modelagem e os DTOs estão prontos; os clientes Feign, a regra de criação do pedido e o controller ainda estão sendo finalizados.

---

## 🏗️ Arquitetura

```text
               ┌────────────────────┐
               │  catalogo-service  │  :8081  GET /api/catalogo/produtos/{id}
               └─────────▲──────────┘
                         │ OpenFeign
┌──────────┐   ┌─────────┴──────────┐
│  Client  │──▶│   pedido-service   │  :8083  (H2 em memória)
└──────────┘   └─────────┬──────────┘
                         │ OpenFeign
               ┌─────────▼──────────┐
               │  cliente-service   │  :8082  GET /api/clientes/{id}
               └────────────────────┘
```

---

## 🧩 Modelo de dados

| Entidade | Tabela | Campos principais |
|---|---|---|
| `Pedido` | `tb_pedidos` | id, clienteId, dataPedido, status, valorTotal, itens |
| `ItemPedido` | `tb_itens_pedido` | id, produtoId, quantidade, preco, pedido |

- Relacionamento **1:N** entre pedido e itens (`cascade = ALL`, `orphanRemoval = true`)
- Validações com **Bean Validation** (`@NotNull`, `@Positive`, `@NotEmpty`)
- DTOs com **Java records** (`CriarPedidoDTO`, `ClienteDTO`, `ProdutoDTO`)

---

## 🛠️ Tecnologias

- **Java 26** + **Spring Boot 4**
- Spring Web MVC · Spring Data JPA · Bean Validation
- **Spring Cloud OpenFeign**
- **H2** (banco em memória) com console habilitado
- Gradle

---

## ▶️ Como rodar

```bash
git clone https://github.com/G-Souto/pedido-service.git
cd pedido-service
./gradlew bootRun
```

- API: `http://localhost:8083`
- Console do H2: `http://localhost:8083/h2-console-pedido` (JDBC URL `jdbc:h2:mem:pedidodb`, usuário `user`)

As URLs dos outros serviços ficam em `application.properties` (`app.catalogo-service.url` e `app.cliente-service.url`).

---

## 🗺️ Próximos passos

- [ ] Ajustar os clientes Feign (`@PathVariable` e import do `ProdutoDTO`)
- [ ] Implementar `PedidoService.criar`: validar cliente e produtos via Feign e calcular o valor total
- [ ] `PedidoController` com `POST /api/pedidos` e `GET /api/pedidos/{id}`
- [ ] Tratamento de erros quando um serviço externo estiver fora
- [ ] Testes unitários do service com mocks dos clientes Feign

---

## 👨‍💻 Autor

**Gustavo Souto de Melo** — [LinkedIn](https://www.linkedin.com/in/gustavo-souto-melo) · [GitHub](https://github.com/G-Souto)

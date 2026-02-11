# Delivery MicroServices

Este projeto implementa uma arquitetura baseada em **microsserviços** para um sistema de **Delivery**. O objetivo é demonstrar como dividir responsabilidades em serviços independentes, escaláveis e de fácil manutenção.

## 🚀 Tecnologias Utilizadas

- **Java / Spring Boot** – Framework principal para criação dos microsserviços  
- **Spring Cloud** – Ferramentas para comunicação e gerenciamento de microsserviços  
- **Eureka Server** – Service Discovery  
- **API Gateway** – Roteamento e balanceamento de requisições  
- **Feign Client** – Comunicação entre serviços  
- **PostgreSQL** – Banco de dados para persistência
- **Kafka** – Service Discovery
- **Docker** – Containerização dos serviços  
- **Postman** – Testes de APIs  

## 📂 Estrutura do Projeto

Cada microsserviço possui seu próprio módulo e responsabilidades específicas:

| Serviço             | Responsabilidade |
|---------------------|------------------|
| **Delivery-Client** | Gerenciar clientes (cadastro, consulta) |
| **Delivery-Order**  | Processar pedidos e status |
| **Delivery-Product**| Catálogo de produtos |
| **Delivery-Payment**| Processar pagamentos |
| **Delivery-Gateway**| API Gateway para roteamento |
| **Delivery-Eureka** | Service Discovery |

## ⚙️ Como Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/ThiagoTecRicardo/Delivery-MicroServices.git

   cd Delivery-MicroServices

   mvn spring-boot:run

   docker-compose up

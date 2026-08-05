# 💰 Budgeting - Gestão Orçamentária Inteligente com IA

![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.7-brightgreen?logo=springboot)
![Spring AI](https://img.shields.io/badge/Spring%20AI-2.0.0-blue)
![Gradle](https://img.shields.io/badge/Gradle-Kotlin%20DSL-028570?logo=gradle)
![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow)

O **Budgeting** é uma aplicação Java backend projetada para simplificar o controle e a gestão de gastos orçamentários. O sistema utiliza **IA Generativa (Spring AI com OpenAI)** para permitir a transcrição de áudios de despesas, assistência via chat e chamada de ferramentas (*Tool Calling*).

---

## 📌 Funcionalidades (Em Andamento)

- 📝 **Gestão de Transações**: Cadastro e categorização de despesas (Mercado, Farmácia, Auto, etc.).
- 🎙️ **Transcrição de Gastos por Voz**: Processamento de áudios informando valores e estabelecimentos via OpenAI Whisper.
- 💬 **Assistente Financeiro (Chat)**: Interação via Chatbot inteligente (`gpt-4o-mini`).
- 🔊 **Síntese de Voz (TTS)**: Respostas em áudio geradas pela IA.
- 🛠️ **Tool Calling / Function Calling**: Integração automática da IA com os casos de uso da aplicação.

---

## 🏛️ Arquitetura

O projeto adota princípios de **Clean Architecture** e **Domain-Driven Design (DDD)** para manter o código modular e testável:

```text
src/main/java/dio/budgeting/
├── application/       # Casos de Uso (Use Cases) e DTOs (Input/Output)
├── controller/        # Endpoints REST (Controllers)
├── domain/            # Entidades, Value Objects, Enums e Interfaces de Repositório
└── infrastucture/     # Implementações concretas de infraestrutura e persistência
```

---

## 🛠️ Tecnologias Utilizadas

* **Linguagem**: Java 25
* **Framework**: Spring Boot 4.0.7
* **Integração com IA**: Spring AI (OpenAI Starter)
* **Build Tool**: Gradle (Kotlin DSL)
* **Produtividade**: Lombok

---

## 🚀 Como Executar

### Pré-requisitos

* **JDK 25** instalado.
* Uma chave de API da OpenAI (**OPENAI_API_KEY**).

### Passos

1. **Clonar o repositório**:
   ```bash
   git clone https://github.com/kauavictorss/budgeting.git
   cd budgeting
   ```

2. **Configurar a variável de ambiente**:
   * **Windows (PowerShell)**:
     ```powershell
     $env:OPENAI_API_KEY="sua-chave-openai-aqui"
     ```
   * **Linux/macOS**:
     ```bash
     export OPENAI_API_KEY="sua-chave-openai-aqui"
     ```

3. **Executar a aplicação**:
   ```bash
   ./gradlew bootRun
   ```

---

## 🧪 Executando os Testes

Para executar a suíte de testes unitários e de integração:

```bash
./gradlew test
```

---

## 📄 Licença

Este projeto está sob desenvolvimento para fins educacionais e de estudo.


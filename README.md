# 📱 App de Controle de Pedidos e Clientes

## 📖 Descrição

O App de Controle de Pedidos e Clientes é uma aplicação Android desenvolvida em Kotlin utilizando Jetpack Compose, criada com o objetivo de auxiliar pequenos comércios no gerenciamento de clientes, produtos e pedidos.

O sistema permite realizar o cadastro, consulta, edição e exclusão de informações de forma simples e organizada, simulando o funcionamento básico de um sistema comercial.

Este projeto foi desenvolvido como atividade acadêmica da disciplina de Programação para Dispositivos Móveis (PDM), aplicando conceitos modernos do desenvolvimento Android.

---

# 🎯 Objetivos do Projeto

- Aplicar os conceitos de desenvolvimento Android utilizando Kotlin.
- Utilizar a interface moderna com Jetpack Compose.
- Implementar persistência de dados local com Room Database.
- Trabalhar com gerenciamento de estados utilizando StateFlow.
- Utilizar Navigation Compose para navegação entre telas.
- Armazenar configurações do usuário utilizando DataStore.
- Desenvolver uma aplicação seguindo boas práticas de arquitetura Android.

---

# 🚀 Funcionalidades

## 🔐 Sistema de Login

- Autenticação de usuário local.
- Validação de usuário e senha.
- Controle de acesso às funcionalidades do sistema.

### Credenciais padrão

| Campo | Valor |
|---------|---------|
| Usuário | admin |
| Senha | 1234 |

---

## 👥 Gerenciamento de Clientes

O sistema permite:

- Cadastrar clientes.
- Editar clientes existentes.
- Excluir clientes.
- Visualizar lista de clientes.

### Informações armazenadas

- Nome
- Telefone
- E-mail
- Cidade

---

## 📦 Gerenciamento de Produtos

O sistema permite:

- Cadastrar produtos.
- Editar produtos.
- Excluir produtos.
- Consultar produtos cadastrados.

### Informações armazenadas

- Nome do produto
- Descrição
- Valor
- Quantidade em estoque

---

## 🛒 Gerenciamento de Pedidos

O sistema permite:

- Criar novos pedidos.
- Associar clientes aos pedidos.
- Associar produtos aos pedidos.
- Informar quantidade desejada.
- Registrar data e horário do pedido.
- Calcular automaticamente o valor total.

### Informações armazenadas

- Cliente
- Produto
- Quantidade
- Data
- Hora
- Valor total

---

## ⚙️ Configurações

As preferências do usuário são armazenadas utilizando DataStore.

Entre as configurações disponíveis estão:

- Armazenamento local de preferências.
- Persistência das configurações após o fechamento do aplicativo.

---

# 🏗️ Tecnologias Utilizadas

O projeto foi desenvolvido utilizando:

- Kotlin
- Android Studio
- Jetpack Compose
- Material Design 3
- Room Database
- DataStore Preferences
- Navigation Compose
- ViewModel
- StateFlow
- Coroutines

---

# 🗄️ Banco de Dados

O aplicativo utiliza o Room Database para armazenamento local.

### Tabelas principais

#### Usuários

Responsável pela autenticação.

Campos:

- id
- usuario
- senha

#### Clientes

Campos:

- id
- nome
- telefone
- email
- cidade

#### Produtos

Campos:

- id
- nome
- descricao
- valor
- estoque

#### Pedidos

Campos:

- id
- clienteId
- produtoId
- quantidade
- dataPedido
- horaPedido
- valorTotal

---

# 📂 Estrutura do Projeto

```text
Projeto_modificado
│
├── app
│   ├── src
│   │   ├── main
│   │   │   ├── java
│   │   │   ├── res
│   │   │   └── AndroidManifest.xml
│   │
│   ├── build.gradle.kts
│
├── gradle
├── settings.gradle.kts
├── build.gradle.kts
└── README.md
```

---

# ▶️ Como Executar o Projeto

## Pré-requisitos

- Android Studio atualizado
- JDK 17 ou superior
- Android SDK instalado
- Emulador Android ou dispositivo físico

---

## Passos

### 1. Extrair o projeto

Extraia o arquivo ZIP recebido.

### 2. Abrir no Android Studio

Selecione:

```text
File → Open
```

e abra a pasta:

```text
Projeto_modificado
```

### 3. Sincronizar o Gradle

Aguarde a sincronização automática do Gradle.

### 4. Executar

Clique em:

```text
Run ▶
```

ou utilize:

```text
Shift + F10
```

---

# 📱 Requisitos Mínimos

- Android 8.0 (API 26) ou superior.
- Aproximadamente 50 MB de armazenamento livre.

---

# 🧪 Arquitetura Utilizada

O projeto segue uma arquitetura baseada em:

- ViewModel para gerenciamento de estado.
- StateFlow para atualização reativa da interface.
- Room para persistência local.
- Compose para construção das telas.
- Navigation Compose para navegação.

Essa estrutura facilita manutenção, escalabilidade e organização do código.

---

# 📚 Conceitos Aplicados

Durante o desenvolvimento foram utilizados conceitos estudados na disciplina:

- Programação orientada a objetos.
- Persistência de dados.
- CRUD completo.
- Banco de dados local.
- Navegação entre telas.
- Gerenciamento de estados.
- Interface declarativa com Compose.
- Arquitetura moderna Android.

---

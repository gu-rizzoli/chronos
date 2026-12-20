<p align="center">
  <img src="docs/images/logo.png" alt="Logo do Chronos" width="140">
</p>

<h1 align="center">Chronos</h1>

<p align="center">
  Aplicativo Android para organizar salas, membros e tarefas, criado para facilitar a comunicação dentro de uma instituição de ensino.<br>
  <strong>Trabalho de Conclusão de Curso — Técnico em Informática para Internet · FITO (Osasco) · 2023</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat&logo=firebase&logoColor=black" alt="Firebase">
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white" alt="Figma">
  <img src="https://img.shields.io/badge/Scrum-6DB33F?style=flat" alt="Scrum">
</p>

> **EN:** Chronos is a native Android app (Java + Firebase) built as our high-school technical course capstone project. Users sign up, create "rooms", invite members by e-mail, and share tasks with due dates that each member can mark as done. The goal was a lighter and simpler alternative to the school's web portal for students and parents.

---

## Sumário

- [O problema](#o-problema)
- [A solução](#a-solução)
- [Funcionalidades](#funcionalidades)
- [Telas](#telas)
- [Tecnologias](#tecnologias)
- [Arquitetura e modelo de dados](#arquitetura-e-modelo-de-dados)
- [Metodologia](#metodologia)
- [Como instalar](#como-instalar)
- [Equipe](#equipe)
- [Aprendizados](#aprendizados)

---

## O problema

A ideia nasceu de uma dificuldade que nós, alunos, enfrentávamos na instituição: **a comunicação**. Pesquisando o tema, vimos que esse é um dos maiores desafios da educação no Brasil.

Na época, alunos e responsáveis consultavam atividades e ocorrências pelo site da escola. Ele era pouco intuitivo para quem não tem costume com tecnologia, e muitas vezes ficava instável, demorava para carregar ou nem carregava as informações.

## A solução

Um **aplicativo de celular** leve, barato de manter e fácil de entender. A proposta do Chronos é organizar a comunicação em **salas**: um professor, coordenador ou líder de grupo cria a sala, adiciona os membros pelo e-mail e publica tarefas com prazo. Cada membro acompanha o que está pendente e marca o que já concluiu.

## Funcionalidades

**Conta e acesso**
- Cadastro com nome, e-mail e senha (com confirmação e mínimo de 6 caracteres)
- Login com e-mail e senha
- Recuperação de senha por e-mail

**Salas**
- Criar, editar e excluir salas
- Adicionar membros pelo e-mail, com validação de e-mail inexistente ou repetido
- Ver o criador e o número de membros de cada sala
- Sair de uma sala

**Tarefas**
- Criar tarefas com título, descrição e data de entrega (com máscara e validação de data)
- Marcar uma tarefa como concluída, com diálogo de confirmação
- Aba separada para as tarefas já concluídas por cada usuário

## Telas

| Início (protótipo) | Criar sala (protótipo) |
|:---:|:---:|
| <img src="docs/images/mockup-home.png" width="230"> | <img src="docs/images/mockup-criar-sala.png" width="230"> |

<details>
<summary><strong>Desenvolvimento no Android Studio</strong></summary>

<br>

**Tela de cadastro (`CriarContaFragment`)**
<img src="docs/images/android-studio-criar-conta.jpg">

**Layout principal com Navigation Component (`activity_main.xml`)**
<img src="docs/images/android-studio-layout.jpg">

**Diálogo de confirmação (`dialog_confirm.xml`)**
<img src="docs/images/android-studio-dialog.jpg">

</details>

<details>
<summary><strong>Back-end no Firebase</strong></summary>

<br>

**Visão geral do projeto**
<img src="docs/images/firebase-overview.jpg">

**Usuários no Authentication** (dados pessoais borrados)
<img src="docs/images/firebase-authentication.jpg">

**Coleções do Cloud Firestore** (dados pessoais borrados)
<img src="docs/images/firebase-firestore.jpg">

</details>

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Linguagem | Java |
| Plataforma | Android nativo (min SDK 24 / Android 7.0 · target SDK 33 / Android 13) |
| Interface | XML Layouts, Material Components, View Binding, Navigation Component, ViewPager com abas, RecyclerView, Navigation Drawer |
| Back-end | Firebase Authentication (e-mail e senha), Cloud Firestore |
| Métricas | Firebase Analytics |
| Design | Figma (protótipos), fonte Inter |
| Gestão | Scrum |

## Arquitetura e modelo de dados

O app segue a estrutura padrão de um projeto Android em Java, organizada em pacotes:

```
br.com.tcc.fito.chronos
├── MainActivity               # Host de navegação (login e cadastro)
├── activity/
│   ├── LoginFragment          # Login e recuperação de senha
│   ├── CriarContaFragment     # Cadastro de usuário
│   ├── HomeActivity           # Lista de salas do usuário
│   ├── CriarEditarSalaActivity# Criação/edição de sala (abas Pessoas e Tarefas)
│   ├── SalaViewActivity       # Visualização da sala (abas Tarefas e Concluídas)
│   ├── adapter/               # Adapters dos RecyclerViews e das abas
│   └── fragments/             # Abas e diálogos (tarefa, confirmação)
├── dto/                       # Modelos: User, Sala, Tarefa, UsuarioTarefaConcluida
└── utils/                     # Validações e máscara de data
```

As informações ficam no **Cloud Firestore**, em três coleções:

```mermaid
erDiagram
    USUARIOS ||--o{ SALAS : "cria (owner)"
    USUARIOS }o--o{ SALAS : "participa (salaIngressada / listMembros)"
    SALAS ||--o{ TAREFAS : "possui (idSala)"
    TAREFAS ||--o{ CONCLUSOES : "usuarioTarefaConcluida"

    USUARIOS {
        string email
        string nome
        array salaIngressada
    }
    SALAS {
        string id
        string nomSala
        string owner
        array listMembros
    }
    TAREFAS {
        string id
        string idSala
        string titulo
        string descricao
        string data
    }
    CONCLUSOES {
        string emailUsuario
        array tarefasConcluidas
    }
```

## Metodologia

Usamos o **Scrum**, uma abordagem ágil, iterativa e incremental. O trabalho foi dividido em *sprints* curtas, e cada uma terminava com uma parte do app funcionando. Escolhemos o Scrum porque ele:

- se adapta bem a mudanças de escopo durante o projeto
- dá transparência sobre o que cada integrante está fazendo
- reduz riscos ao entregar e testar aos poucos
- permite melhorar o produto continuamente com base no feedback

O processo passou por levantamento das necessidades do público-alvo, prototipação no Figma, desenvolvimento, testes com usuários e ajustes.

## Como instalar

O APK de demonstração está disponível na aba [**Releases**](../../releases) deste repositório.

1. Baixe o arquivo `chronos.apk` no celular (Android 7.0 ou superior)
2. Permita a instalação de apps de fontes desconhecidas quando o Android pedir
3. Abra o Chronos, crie uma conta e faça login

> O app depende do projeto Firebase original. Se ele estiver desativado, o login e as salas não vão funcionar.

## Equipe

Projeto da **Equipe Épsilon**, 3º ano do curso técnico em Informática para Internet integrado ao Ensino Médio — FITO, Osasco (2023).

- Anthony Kafer
- Felipe Bianchi
- Gustavo Rizzoli
- Vitor Paparela

## Aprendizados

- Desenvolvimento Android nativo em Java, do protótipo ao APK
- Autenticação e banco de dados NoSQL em nuvem com Firebase
- Modelagem de dados orientada a documentos
- Trabalho em equipe com Scrum
- Pensar no usuário: um app simples para quem não tem costume com tecnologia

---

<p align="center"><sub>Projeto acadêmico sem fins comerciais.</sub></p>


<div align="center">

<img src="./logo/logo-materna.jpeg" width="220" alt="Logo Materna">

# 🍼 Materna

### Conectando doadoras, compartilhando vida.

**Trabalho de Conclusão de Curso — Desenvolvimento de Sistemas | SENAI 2026**

![Status](https://img.shields.io/badge/Status-Em_Desenvolvimento-C85B63?style=for-the-badge)
![Equipe](https://img.shields.io/badge/Equipe-TechBridge-8A7B76?style=for-the-badge)

</div>

---

## 💗 Sobre o Projeto

O **Materna** é um projeto desenvolvido pela equipe **TechBridge** como Trabalho de Conclusão de Curso (TCC) em Desenvolvimento de Sistemas no SENAI.

Seu objetivo é **conectar potenciais doadoras de leite humano às instituições responsáveis pela coleta e gerenciamento das doações**, facilitando a comunicação, a conscientização e a organização do processo.

A solução é composta por duas plataformas integradas:

- 📱 **Materna Mobile:** aplicativo destinado às doadoras, permitindo encontrar instituições, participar de jornadas de doação e agendar coletas.
- 🖥️ **Materna Web:** plataforma destinada às instituições, permitindo gerenciar doadoras, campanhas, jornadas e agendamentos.

---

## 🧭 Navegação do Ecossistema

| Você é... | Comece por |
| :--- | :--- |
| Gestor ou avaliador | Este README e a [documentação acadêmica](https://drive.google.com/drive/folders/1JHWTCX9ZNokSDTzxujf3_-QUXlZMfTwH?usp=sharing) |
| Desenvolvedor da plataforma web | [Materna Web](https://github.com/EstRufi/Materna-Front_End) |
| Desenvolvedor mobile | [Materna Mobile](https://github.com/gustavidal/materna-mobile) |
| Desenvolvedor do servidor | [Materna Backend](https://github.com/Alveszx1/materna-backend) |
| Responsável por banco e integrações | [Materna Microserviços](https://github.com/0xCosme/Materna-API) |

---

## 🏗️ Arquitetura da Solução

```text
                         ┌──────────────────────┐
                         │  Materna Mobile      │
                         │  Kotlin + Compose    │
                         │  Doadoras            │
                         └──────────┬───────────┘
                                    │ REST
                                    ▼
┌──────────────────────┐   ┌──────────────────────┐   ┌──────────────────────┐
│  Materna Web         │──▶│  Materna Backend     │──▶│  Banco de Dados      │
│  Vue.js              │   │  Node.js / API       │   │  MySQL               │
│  Instituições        │   │                      │   │                      │
└──────────────────────┘   └──────────┬───────────┘   └──────────────────────┘
                                      │ REST
                                      ▼
                            ┌──────────────────────┐
                            │  Materna             │
                            │  Microserviços        │
                            │  Go / integrações     │
                            └──────────────────────┘
```

Cada repositório mantém uma responsabilidade específica. Os clientes web e mobile consumem os serviços da API principal, enquanto os microserviços concentram integrações e processos independentes da plataforma.

---

## 🎬 Vídeo Pitch

<div align="center">

[![Vídeo Pitch Materna](https://img.youtube.com/vi/hpLJpTSXzyU/hqdefault.jpg)](https://youtu.be/hpLJpTSXzyU)

**[▶ Assista ao vídeo pitch do Materna](https://youtu.be/hpLJpTSXzyU)**

</div>

---

## 🛠️ Tecnologias Utilizadas

| Área | Tecnologias |
| :--- | :--- |
| 📱 Mobile | Kotlin e Jetpack Compose |
| 🖥️ Frontend | Vue.js |
| ⚙️ Backend | Node.js |
| 🔧 Microserviços | Go (Golang) |
| 🗄️ Banco de Dados | MySQL |

---

## 📁 Documentação do Projeto

Toda a documentação acadêmica e os materiais de desenvolvimento estão disponíveis no Google Drive.

📂 **[Acessar a documentação do Materna](https://drive.google.com/drive/folders/1JHWTCX9ZNokSDTzxujf3_-QUXlZMfTwH?usp=sharing)**

### Entregas

| Entrega | Data | Link |
| :--- | :---: | :--- |
| Requisitos | 04/09/2026 | [Acessar](https://drive.google.com/drive/folders/1x9TW3fO4i1pogS4_J4FyAs6P8WqhR0Xg?usp=sharing) |
| Protótipos Web | 26/08/2026 | [Figma](https://www.figma.com/design/WngcQuhgkNVDAqnnDy7xYH/Prot%C3%B3tipos-Web---Institui%C3%A7%C3%A3o?node-id=0-1&t=HWu16BjKlSTmhdgX-1) |
| Protótipos Mobile | 26/08/2026 | [Figma](https://www.figma.com/design/W64yJxuKHD2agLgkv2nI7S/Prot%C3%B3tipos-Mobile---Doadora?node-id=0-1&t=Coh8RlvCXnHgHF6T-1) |
| EAP / WBS | 18/09/2026 | [Miro](https://miro.com/app/board/uXjVHpdBP2k=/?share_link_id=947249599009) |
| Modelagem Conceitual | 16/09/2026 | [Acessar](https://drive.google.com/drive/folders/1bWsrCBoNuZ8AL59KFEOoFjzjGM4lVk4y?usp=sharing) |
| Modelagem Lógica | 25/09/2026 | [Acessar](https://drive.google.com/drive/folders/1dlD_CBtXXZBh-XgaUjULbEiZ8UyjupHn?usp=sharing) |
| TAP | 21/09/2026 | [Acessar](./TAP.md) |
| Swagger | 02/10/2026 | [Acessar](https://drive.google.com/drive/folders/1E469t7uGYBsIuuygANjqv9Oh6KVr6tpj?usp=sharing) |

---

## 🔗 Repositórios

| Plataforma | Repositório |
| :--- | :--- |
| Backend | [Materna Backend](https://github.com/Alveszx1/materna-backend) |
| Microserviços | [Materna Microserviços](https://github.com/0xCosme/Materna-API) |
| Frontend | [Materna Web](https://github.com/EstRufi/Materna-Front_End) |
| Mobile | [Materna Mobile](https://github.com/gustavidal/materna-mobile) |

---

## 👥 Equipe TechBridge

<div align="center">

<img src="./logo/logo-techbridge.jpeg" width="180" alt="Logo TechBridge">

</div>

| Integrante | Responsabilidade | GitHub | LinkedIn |
| :--- | :--- | :--- | :--- |
| Bruno Haddad Alves | Backend | [Alveszx1](https://github.com/Alveszx1) | [LinkedIn](https://www.linkedin.com/in/brunohaddadalves/) |
| Cosme Cruz Ribeiro | Banco de Dados e Microserviços | [0xCosme](https://github.com/0xCosme) | [LinkedIn](https://www.linkedin.com/in/cosme-ribeiro/) |
| Estela Rufino Brito | Frontend e Requisitos | [EstRufi](https://github.com/EstRufi) | [LinkedIn](https://www.linkedin.com/in/estela-rufino/) |
| Evellyn Santiago de Souza | Frontend e Requisitos | [evlynwn](https://github.com/evlynwn) | [LinkedIn](http://linkedin.com/in/evellyn-santiago-b6b5a5382/) |
| Gustavo Vidal de Abreu | Gestão e Mobile | [gustavidal](https://github.com/gustavidal) | [LinkedIn](https://www.linkedin.com/in/gustavvidal/) |

---

<div align="center">

**🍼 Materna | TechBridge | SENAI — 2026**

*Tecnologia conectando pessoas e transformando cuidado em solidariedade.*

</div>

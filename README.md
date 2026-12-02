# 🧠 Plataforma de Apoio à Reabilitação Cognitiva com Gamificação

> **Unidade Curricular:** Programação de dispositivos móveis 
> **Instituição:** Universidade Lusófona  
> **Autor:** Duarte Couto/ Tiago
> **Data:** Novembro de 2026  

---

## 📋 Sobre o Projeto

Aplicação móvel destinada a apoiar processos de reabilitação cognitiva através de exercícios interativos e mecanismos de gamificação. O sistema funciona como uma ferramenta complementar ao acompanhamento clínico presencial, ajudando os pacientes a manter a rotina e a motivação através de pontos, medalhas e desafios, enquanto permite aos terapeutas monitorizar o progresso e personalizar planos de reabilitação remotamente.

---

## 👥 Perfis de Utilizador

* **Paciente:** Consulta o plano atribuído, realiza exercícios cognitivos, acompanha a evolução, acumula pontos/medalhas e comunica com o terapeuta.
* **Terapeuta:** Gere a lista de pacientes associados, cria e ajusta planos de reabilitação, analisa dashboards de progresso e recomenda atividades.
* **Administrador:** Gere contas de utilizadores, permissões de acesso e o funcionamento geral da plataforma.
* *(Em análise)* **Familiar / Cuidador:** Perfil complementar para apoio ao paciente na rotina diária.

---

## 🚀 Funcionalidades Principais (MVP - *Must Have*)

### Autenticação e Gestão
- [x] Registo e autenticação de utilizadores com controlo de acessos por perfil (`RF-01` a `RF-03`)
- [x] Gestão de perfis e associação validada entre paciente e terapeuta (`RF-04`, `RF-05`)

### Reabilitação Cognitiva
- [x] Criação, edição e consulta de planos de reabilitação personalizados (`RF-08` a `RF-10`)
- [x] Biblioteca de exercícios cognitivos e execução interativa com registo de resultados (`RF-11` a `RF-13`)

### Gamificação e Acompanhamento
- [x] Sistema de atribuição de pontos e medalhas virtuais por etapas concluídas (`RF-17`, `RF-18`)
- [x] Consulta de progresso individual e dashboard analítico para o terapeuta (`RF-23`, `RF-24`)
- [x] Canal de comunicação direta entre paciente e terapeuta (`RF-22`)

---

## 🗂️ Modelo Conceptual de Dados

A arquitetura de dados baseia-se nas seguintes entidades principais:
* **Utilizadores:** `Utilizador`, `Paciente`, `Terapeuta`
* **Reabilitação:** `Plano de Reabilitação`, `Exercício`, `Exercício do Plano`, `Resultado`, `Sessão`
* **Gamificação & Interação:** `Pontuação`, `Medalha`, `Mensagem`

---

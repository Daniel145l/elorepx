# Elorepx

**Uma plataforma web para incentivo e preparação de estudantes para olimpíadas científicas usando gamificação e inteligência artificial.**

🔗 **Aplicação:** https://elorepx.vercel.app

> Projeto desenvolvido como Trabalho de Conclusão de Curso (TCC) em Engenharia de Software — Universidade Federal do Ceará.
> **Autor:** Daniel Lucas Ulisses Magalhães · **Orientador:** Victor Pinheiro

---

## 📌 Sobre o projeto

Muitos estudantes da educação básica, especialmente de escolas públicas, nunca chegam a participar de olimpíadas científicas. Os motivos mais recorrentes, identificados em entrevistas com professores e ex-olímpicos durante a elicitação de requisitos, são a **falta de divulgação**, a **falta de incentivo** e a **escassez de material de qualidade em português**.

O Elorepx busca atacar esse problema em duas frentes:

1. **Incentivar:** mostrar a importância das olimpíadas (prestígio, bolsas, viagens, oportunidades), apresentar relatos de alunos olímpicos, biografias de cientistas, conteúdo científico dinâmico e recursos de estudo curados em português.
2. **Preparar:** oferecer quizzes por nível de dificuldade, com correção determinística, progressão gamificada (XP, níveis, medalhas e missões) e explicações complementares geradas por IA.

### Decisões de projeto

- **A IA não corrige questões.** A correção é feita contra um gabarito cadastrado; o modelo de linguagem apenas gera explicações complementares e curiosidades, reduzindo o risco de uma alucinação afetar a avaliação do aluno.
- **Gamificação determinística.** XP, níveis e medalhas são calculados por regras fixas, sem depender de IA, reduzindo custo, complexidade e risco.
- **Sem ranking entre usuários.** Dado o contexto socioeconômico vulnerável do público-alvo, evitou-se a comparação pública de desempenho para não gerar efeito desmotivador.
- **Segurança no acesso aos dados.** O Supabase é acessado com políticas de Row Level Security (RLS), de modo que cada usuário só enxerga os próprios dados.
- **Minimização de dados.** O cadastro coleta apenas e-mail e apelido, em conformidade com a LGPD, já que o público inclui menores de idade.

### Público-alvo

- **Alunos** do ensino fundamental e médio.
- **Professores** que desejam usar a plataforma como apoio metodológico e como ponto de partida para discussões sobre olimpíadas.

---
 
## ✨ Funcionalidades
 
Os requisitos abaixo seguem o Documento de Requisitos (V2) do projeto. ✅ implementado · 🚧 em andamento · ⏳ planejado.
 
### Autenticação e Perfil
 
| ID | Funcionalidade | Prioridade | Status |
| --- | --- | --- | --- |
| RF-01 | Cadastro de usuário (e-mail, senha e apelido; dados mínimos) | Alta | ✅ |
| RF-02 | Login de usuário | Alta | ✅ |
| RF-03 | Perfil com XP, nível, barra de progresso e medalhas | Alta | ✅ |
 
### Divulgação e Conteúdo sobre Olimpíadas
 
| ID | Funcionalidade | Prioridade | Status |
| --- | --- | --- | --- |
| RF-04 | Divulgação das olimpíadas (descrição, sites e redes oficiais) | Alta | ✅ |
| RF-05 | Importância das olimpíadas na vida acadêmica | Média | ✅ |
| RF-06 | Relatos de alunos olímpicos (vídeos, fotos e textos) | Alta | ⏳ |
| RF-07 | Biografias de cientistas | Baixa | ✅ |
| RF-08 | Calendário de olimpíadas (inscrições, provas e resultados) | Alta | ⏳ |
 
### Quizzes e Avaliação
 
| ID | Funcionalidade | Prioridade | Status |
| --- | --- | --- | --- |
| RF-09 | Questões preparatórias para as principais olimpíadas | Alta | ✅ |
| RF-10 | Quizzes separados por nível de dificuldade | Alta | ✅ |
| RF-11 | Feedback imediato (correção determinística contra gabarito) | Alta | ✅ |
 
### Gamificação
 
| ID | Funcionalidade | Prioridade | Status |
| --- | --- | --- | --- |
| RF-12 | Sistema de XP e progressão por níveis narrativos | Alta | ✅ |
| RF-13 | Medalhas e conquistas | Média | ✅ |
| RF-14 | Missões de estudo (estáticas, sem expiração automática) | Baixa | ✅ |
 
### Inteligência Artificial
 
| ID | Funcionalidade | Prioridade | Status |
| --- | --- | --- | --- |
| RF-15 | Explicação complementar pós-questão via IA | Alta | ✅ |
| RF-16 | Curiosidades científicas do cotidiano via IA | Média | ✅ |
 
### Conteúdo Científico e Recursos de Estudo
 
| ID | Funcionalidade | Prioridade | Status |
| --- | --- | --- | --- |
| RF-17 | Conteúdo dinâmico de ciência via APIs externas (ex.: NASA) | Alta | ✅ |
| RF-18 | Ciência e cotidiano (respostas a perguntas do dia a dia, dicas de filmes e séries) | Alta | ✅ |
| RF-19 | Canais e recursos de estudo curados (vídeos, sites, jogos e atividades) | Média | ⏳ |
| RF-20 | Curadoria de conteúdo de estudo avançado em português | Média | ⏳ |
 
### Feedback e Suporte
 
| ID | Funcionalidade | Prioridade | Status |
| --- | --- | --- | --- |
| RF-21 | Sistema de feedback sobre a plataforma e os conteúdos | Média |  |
 
---

## 🏗️ Arquitetura

O Elorepx segue uma arquitetura cliente-servidor com **BaaS** (Backend as a Service). O frontend autentica o usuário diretamente no Supabase e consome a API própria (Node.js/Express) para as regras de negócio. É essa API que acessa o banco e que se comunica com o provedor de LLM, de modo que a chave de IA nunca fica exposta no cliente.

```
                  ┌───────────────────────┐        ┌───────────────────┐
                  │ Supabase (BaaS)       │        │ DeepSeek API      │
                  │ PostgreSQL + Auth     │        │ (LLM)             │
                  └──────▲────────▲───────┘        └─────────▲─────────┘
        Supabase Client  │        │ PostgREST                │ HTTPS/REST
         (autenticação)  │        │ (leitura/escrita)        │ (prompts)
                         │        │                          │
 ┌─────────┐  HTTPS  ┌───┴────────┴──┐   JSON/REST   ┌───────┴───────────┐
 │Estudante├────────►│ Frontend      ├──────────────►│ Backend (API)     │
 └─────────┘         │ Vue + TS      │               │ Node.js + Express │
                     └───────────────┘               └───────────────────┘
                     Plataforma Elorepx
```

### Fluxo de uma questão

1. O aluno envia a resposta pelo frontend.
2. O backend corrige de forma determinística contra o gabarito cadastrado (RF-11) e devolve o resultado imediatamente.
3. O backend atualiza XP, nível e medalhas (RF-12, RF-13) no PostgreSQL via Supabase.
4. Em seguida, o backend solicita ao LLM a explicação complementar (RF-15), sem bloquear o feedback do passo 2.

### Padrão Strategy para IA

O acesso ao LLM é encapsulado pelo padrão **Strategy**: cada provedor (atualmente DeepSeek) implementa uma interface comum. Isso permite trocar de provedor, ou comparar modelos, sem alterar as regras de negócio.

### Estrutura do repositório

```
elorepx/
├── frontend/    # Aplicação web (Vue.js + TypeScript + TailwindCSS)
├── backend/     # API RESTful (Node.js + Express) e regras de negócio
├── database/    # Scripts, esquema e migrações do Supabase/PostgreSQL
└── README.md
```

---

## 🛠️ Tecnologias

| Camada | Tecnologia |
| --- | --- |
| Frontend | Vue.js, TypeScript, TailwindCSS (mobile-first) |
| Backend | Node.js, Express |
| Banco de dados | PostgreSQL (Supabase) |
| Autenticação | Supabase Auth |
| IA (LLM) | DeepSeek API, via padrão Strategy |
| APIs externas | NASA Open APIs (RF-17) |
| Hospedagem | Frontend na Vercel · Backend: [informar] |

---

## 🚀 Como executar localmente

### Pré-requisitos

- Node.js 24.14.0 ou superior e npm
- Um projeto no [Supabase](https://supabase.com) (banco PostgreSQL e Auth)
- Chave de API da [DeepSeek](https://platform.deepseek.com)
- Chave de API da NASA (https://api.nasa.gov)

### 1. Clonar o repositório

```bash
git clone https://github.com/Daniel145l/elorepx.git
cd elorepx
```

### 2. Banco de dados (Supabase)

Crie um projeto no Supabase e aplique o esquema e as políticas de acesso (RLS) contidos em `database/`:

```bash
# [ex.: execute os scripts SQL de database/ no SQL Editor do Supabase,
#  ou use a CLI: supabase db push]
```

### 3. Backend

```bash
cd backend
npm install
cp .env.example .env   # preencha as variáveis
npm run dev
```

### 4. Frontend

```bash
cd frontend
npm install
cp .env.example .env   # preencha as variáveis
npm run dev
```

A aplicação ficará disponível em `http://localhost:[porta]`.

---

## 🔐 Variáveis de ambiente

### Frontend

| Variável | Descrição |
| --- | --- |
| `[VITE_]SUPABASE_URL` | URL do projeto Supabase |
| `[VITE_]SUPABASE_ANON_KEY` | Chave pública (anon) do Supabase, protegida por RLS |
| `[VITE_]API_URL` | URL do backend |

### Backend

| Variável | Descrição |
| --- | --- |
| `SUPABASE_URL` | URL do projeto Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | Chave de serviço do Supabase. **Somente no backend; nunca no frontend nem no Git** |
| `DEEPSEEK_API_KEY` | Chave da API da DeepSeek |
| `NASA_API_KEY` | Chave da API da NASA |

---

## 📐 Requisitos não funcionais

- **Usabilidade:** paleta de cores claras e diversas para manter a atenção do público jovem.
- **Responsividade:** abordagem *mobile-first*, adaptada a desktop, tablet e smartphone.
- **Compatibilidade:** duas últimas versões de Chrome, Firefox, Safari e Edge.
- **Manutenibilidade:** API documentada com OpenAPI/Swagger.
- **Privacidade:** minimização de dados de menores, conforme a LGPD (RNF-05 do documento de requisitos).

---

## 🗺️ Roadmap

- [ ] Concluir requisitos de prioridade alta (MVP)
- [ ] Validação com professores e alunos
- [ ] Missões com renovação automática (diárias/semanais)
- [ ] Integração com Google Classroom
- [ ] Expansão do banco de questões para outras olimpíadas

---

## 🤝 Feedback

Sugestões e relatos de problemas podem ser enviados pelo sistema de feedback da própria plataforma (RF-21) ou pelas [Issues](https://github.com/Daniel145l/elorepx/issues) deste repositório.

---

## 🎓 Contexto acadêmico

Este repositório é parte do TCC **"Elorepx: uma plataforma web para incentivo e preparação de estudantes para olimpíadas científicas usando gamificação e inteligência artificial"**, apresentado ao curso de Engenharia de Software da Universidade Federal do Ceará, 2026.

# FIAP - Faculdade de Informática e Administração Paulista

---

## Nome do projeto

CardioIA - Ir Além 2 - Fase 2

---

## Nome do grupo

CardioIA Team

---

## 🧑‍💻 Integrantes:

* Maison Wendrel Bezerra Ramos – RM: 565616
* Italo Domingues – RM: 561787

---

## 🧑‍🏫 Professores:

### Tutor(a)

* Caique Nonato da Silva Bezerra

### Coordenador(a)

* André Godoi Chiovato

---

## 📄 Descrição

O CardioIA – IR Além 2 é a evolução do sistema desenvolvido anteriormente, agora com foco na simulação de um ambiente completo de análise de sinais de eletrocardiograma (ECG), integrando interface web, processamento de dados e visualização de resultados em tempo real.

Diferente da fase anterior, que utilizava um modelo treinado com dados clínicos estruturados, esta fase introduz a manipulação de sinais numéricos de ECG, permitindo simular análises mais próximas de cenários reais da área médica.

O sistema permite que o usuário selecione pacientes cadastrados, insira ou gere sinais de ECG e execute uma análise automatizada que retorna:

* Classificação do exame (Normal, Anormal ou Indefinido)
* Nível de confiança da análise (%)
* Grau de incerteza (%)
* Diagnóstico interpretável em linguagem natural

A arquitetura foi mantida e aprimorada, sendo composta por:

* **Backend (Python + FastAPI)**: responsável por processar os dados de ECG, aplicar regras de classificação simuladas e retornar os resultados via API.
* **Frontend (React + Vite)**: responsável pela interface interativa, gerenciamento de pacientes, consultas, visualização de resultados e histórico.

Além disso, foram implementadas funcionalidades adicionais como:

* Geração automática de dados de ECG simulados
* Dashboard com indicadores de desempenho
* Histórico persistente de análises realizadas
* Sistema de status visual com cores (verde, amarelo e vermelho)
* Integração completa entre consultas, pacientes e exames

O projeto representa uma aplicação prática de conceitos de desenvolvimento full stack, simulação de inteligência artificial e experiência do usuário aplicada à área da saúde.

---

## 🔗 Base de Dados

Nesta fase, não foi utilizado um dataset direto para inferência em tempo real.

Os dados de ECG utilizados são:

* Simulados pelo sistema para testes
* Inseridos manualmente pelo usuário

Base conceitual utilizada (referência do projeto anterior):

👉 https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset

---

## 🎥 Vídeo do Projeto

Demonstração do funcionamento do sistema:

👉 **https://youtu.be/Ta0IeP7fHSE?si=y5RjDvqJoHSZHqOD**

---

## 📁 Estrutura de pastas

Dentre os arquivos e pastas presentes na raiz do projeto, definem-se:

* backend: API desenvolvida em Python (FastAPI) responsável pela lógica de análise
* frontend: Aplicação web em React responsável pela interface do usuário
* notebooks: Arquivos utilizados para experimentação e estudos (quando aplicável)
* src: Código fonte da aplicação frontend
* public: Arquivos públicos da interface
* services: Camada de comunicação com API
* contexts: Gerenciamento de estado global (ex: autenticação)
* pages: Páginas principais do sistema (Dashboard, ECG, Histórico, etc.)
* components: Componentes reutilizáveis da interface
* README.md: Documentação principal do projeto

---

## 🔧 Como executar o código

### Pré-requisitos

* Python 3.x
* Node.js
* npm
* VS Code

---

### ▶ Backend

```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install fastapi uvicorn
uvicorn main:app --reload

# 🏥 Assistente Clínico Automatizado SNS24 (RAG & LLM)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Web%20Backend-green?style=for-the-badge&logo=flask&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-RAG%20Pipeline-orange?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-black?style=for-the-badge)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20Store-blue?style=for-the-badge)

Um sistema inteligente de triagem clínica baseado nos protocolos reais do SNS24, construído com uma arquitetura **RAG (Retrieval-Augmented Generation)** a correr inteiramente de forma local. Utiliza LangChain, ChromaDB e os modelos do Ollama para avaliar sintomas relatados pelo doente e recomendar o nível de encaminhamento rigoroso (Emergência, Urgente, Consulta ou Auto-cuidado), mitigando o risco de alucinações através de regras de *Prompt Engineering* estritas.

## 🏗️ Arquitetura do Sistema

Este projeto adota uma arquitetura modular moderna que cruza web development com Inteligência Artificial Generativa de código aberto:

1. **Backend API (Flask):** Servidor Python minimalista que expõe um *endpoint* REST (`/api/chat`) e interage com o pipeline de Inteligência Artificial.
2. **RAG Pipeline (LangChain):** Orquestração da extração de informação. Transforma o ficheiro estruturado de protocolos (`protocolos_triagem.txt`) em fragmentos indexáveis e injeta dinamicamente as secções mais relevantes no contexto do *prompt*.
3. **Base de Dados Vetorial (ChromaDB):** Armazena os *embeddings* localmente na pasta `chroma_projeto2`, permitindo pesquisas semânticas rápidas com base nos sintomas descritos pelo utilizador.
4. **Modelos Locais (Ollama):** 
   - **LLM:** Utiliza o `llama3.2` configurado com **temperatura 0.0** para garantir respostas clínicas determinísticas, lógicas e sem inventar dados.
   - **Embeddings:** Utiliza o `nomic-embed-text` para a criação das representações vetoriais de texto.
5. **Frontend Web (HTML/CSS/JS):** Uma interface interativa que emula uma janela de *chat* de atendimento ao cliente, capaz de ler e formatar os campos obrigatórios da resposta do robô através de injeção dinâmica no DOM.

---

## ✨ Funcionalidades Principais

- **Triagem Estruturada e Segura:** O modelo atua sob um *Prompt* estrito que o obriga a classificar os casos em quatro níveis exatos definidos pelos fluxogramas do SNS24, extraindo provas textuais do documento antes de sugerir uma ação.
- **Prevenção de Alucinações (Anti-Hallucination):** Regras de ouro expressamente definidas para proibir o modelo de inferir sintomas não relatados ou de associar sintomas ao protocolo incorreto.
- **Memória de Sessão Acumulada:** O sistema retém os sintomas inseridos numa mesma sessão e junta-os numa *string* global, oferecendo um diagnóstico mais preciso à medida que o doente fornece mais informações.
- **Ferramentas de Controlo (Comandos Especiais):**
  - Escrever **`limpar`** no chat limpa a memória do servidor para iniciar o atendimento de um novo doente.
  - Escrever **`debug`** revela diretamente na interface os blocos de texto que o sistema RAG encontrou na base de dados vetorial como sendo os mais relevantes.

---

## ⚕️ Protocolos Clínicos Integrados

A base de conhecimento (`protocolos_triagem.txt`) foi adaptada dos fluxogramas do SNS24 e suporta os seguintes quadros:
* Asma e Aspergilose Broncopulmonar Alérgica (ABPA)
* Alergias Alimentares e a Animais de Estimação
* Alergia a Picadas de Insetos e Látex
* Reações a Medicamentos (Penicilina, AINEs, Anestésicos)
* Condições Dermatológicas (Dermatite, Urticária, Angioedema)
* Quadros de Vias Aéreas/Oculares (Rinossinusite, Rinite, Conjuntivite)
* **Anafilaxia** (Protocolo de emergência transversal máxima)

---

## ⚙️ Pré-requisitos e Instalação

Como o processamento da inteligência artificial é 100% local (preservando a privacidade de dados médicos), irás precisar do seguinte ambiente:

1. **Python 3.8+** instalado.
2. **[Ollama](https://ollama.com/)** instalado na tua máquina para correr os modelos locais de inferência.

### Configuração Passo a Passo

1. **Instalar os modelos necessários no Ollama:**
   Abre um terminal no teu sistema operativo e executa:
```bash
   ollama pull llama3.2
   ollama pull nomic-embed-text

```

2. **Clonar o Repositório e Navegar para a pasta:**
```bash
git clone [https://github.com/teu-utilizador/sns24-rag-triage-system.git](https://github.com/teu-utilizador/sns24-rag-triage-system.git)
cd sns24-rag-triage-system

```


3. **Instalar as dependências Python:**
Instala os módulos necessários presentes no ficheiro de dependências:


```bash
pip install -r requirements.txt

```



---

## 🚀 Guia de Execução

1. Certifica-te que a aplicação do **Ollama** está a correr em segundo plano no teu computador.
2. No diretório raiz do projeto, inicia o servidor Flask:
```bash
python app.py

```


3. Aguarda que o sistema crie a base de dados vetorial local (primeira execução). A consola indicará quando o servidor arrancar.


4. Abre o teu navegador e acede ao portal de atendimento em:
👉 **`http://localhost:1338`**


---

## 💬 Interação com o Chatbot

No ecrã principal, relata os sintomas de forma natural:

> *"O doente tem falta de ar que começou subitamente após tomar penicilina e tem os lábios um pouco inchados."*

A resposta fornecida será estritamente estruturada e colorida na interface:

* **Raciocínio**
* **Protocolo Principal**
* **Avaliação de Sintomas**
* **Encaminhamento** (Emergência, Urgente, Consulta ou Auto-cuidado)
* **Porquê** e **O que fazer agora**
* **Sinais de Alerta**

---

*Aviso: Este projeto tem fins puramente académicos para demonstração do uso de Retrieval-Augmented Generation (RAG). As respostas geradas não substituem de forma alguma o aconselhamento médico profissional do SNS24 nem o contacto formal com o INEM (112).*

```

```

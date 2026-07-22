# 🚀 Projeto Imersão Arquitetura Web com IA - Alura

Projeto desenvolvido durante a **Imersão Arquitetura Web com IA da Alura**, onde construí uma aplicação web completa trabalhando conceitos de **Frontend, Backend, APIs, HTTP e segurança**.

A aplicação foi desenvolvida com uma arquitetura separando o **frontend** responsável pela interface do usuário e o **backend** responsável pelo gerenciamento dos dados e disponibilização de uma API.

---

## 📌 Sobre o Projeto

O projeto consiste em uma aplicação web que apresenta informações de personagens relacionados à tecnologia e inteligência artificial.

Durante o desenvolvimento foram aplicados conceitos como:

- Criação de interfaces web
- Organização de projetos Frontend e Backend
- Consumo e criação de APIs
- Estruturação de respostas utilizando JSON
- Criação de endpoints
- Comunicação HTTP entre aplicações
- Organização de arquivos estáticos
- Conceitos básicos de segurança em aplicações web

---

# 🖥️ Frontend

O frontend foi desenvolvido para criar a interface visual da aplicação, utilizando tecnologias web tradicionais.

### Tecnologias utilizadas:

- HTML5
- CSS3
- JavaScript

### Responsabilidades:

- Estrutura da página
- Estilização da interface
- Interação com o usuário
- Exibição das informações vindas da API

---

# ⚙️ Backend

O backend foi desenvolvido utilizando **Python com FastAPI**, criando uma API responsável por fornecer os dados da aplicação.

### Tecnologias utilizadas:

- Python
- FastAPI
- Uvicorn

### Responsabilidades:

- Criação dos endpoints
- Gerenciamento dos dados
- Retorno de informações em formato JSON
- Disponibilização de imagens através da API

---

# 📂 Estrutura do Projeto

```
projeto-imersao-alura/
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── backend/
│   ├── main.py
│   ├── figurinhas/
│   │   ├── imagens dos personagens
│   │
│   └── requirements.txt
│
└── README.md
```

---

# ▶️ Como executar o projeto

## 1. Clone o repositório

```bash
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
```

---

# 🔹 Executando o Backend

Entre na pasta do backend:

```bash
cd backend
```

Crie e ative um ambiente virtual:

Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

Execute o servidor:

```bash
uvicorn main:app --reload
```

O backend ficará disponível em:

```
http://127.0.0.1:8000
```
## 🔍 Testando o Backend

Com o servidor em execução, adicione `/figurinhas` à URL do backend para visualizar a resposta da API em formato JSON.

Exemplo:

```
http://127.0.0.1:8000/figurinhas
```
---

# 🔹 Executando o Frontend

Abra a pasta:

```
frontend
```

Execute o arquivo:

```
index.html
```

ou utilize a extensão **Live Server** no VS Code.

---

# 📸 Resultado do Projeto


```
<img width="1439" height="805" alt="album_alura" src="https://github.com/user-attachments/assets/0f97a703-3858-498c-8fa1-16807c260f43" />

<img width="1439" height="811" alt="alura_github_readme" src="https://github.com/user-attachments/assets/b76238b5-30ea-4744-9d90-0f0715857d61" />

```

---

# 📚 Aprendizados

Durante essa imersão desenvolvi conhecimentos em:

✅ Estruturação de aplicações web  
✅ Comunicação entre Frontend e Backend  
✅ Desenvolvimento de APIs REST  
✅ Uso do framework FastAPI  
✅ Manipulação de dados em JSON  
✅ Conceitos de HTTP  
✅ Organização de projetos

---


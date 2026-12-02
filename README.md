[readme_md.md](https://github.com/user-attachments/files/35716252/readme_md.md)
# 🍽️ A Nossa Restaurante

Aplicação web desenvolvida para o **A Nossa Restaurante**, integrando backend em **Python** com **Flask** e banco de dados **SQLite3** (com carga inicial a partir de `produtos_seed.json`) a um frontend em **HTML**, **CSS** e **JavaScript** (`frontend/index.html`, `frontend/estilos.css`, `frontend/cardapios.js` e `frontend/script.js`).

## 🛠️ Tecnologias e Bibliotecas Utilizadas

### Backend e Banco de Dados
* **Python** (versão especificada em `runtime.txt`) — Linguagem principal da aplicação e da API.
* **Flask** — Framework web responsável por servir o frontend e expor as rotas/API da aplicação.
* **sqlite3** — Biblioteca padrão do Python para persistência de dados em banco relacional SQLite local.
* **Gunicorn** *(comum em `Procfile`)* — Servidor WSGI para execução da aplicação em produção.

### Frontend e Dados
* **HTML5** (`frontend/index.html`) — Estrutura da interface web.
* **CSS3** (`frontend/estilos.css`) — Estilos visuais e layout da aplicação.
* **JavaScript** (`frontend/cardapios.js` e `frontend/script.js`) — Lógica de cardápios, interações da interface e comunicação com o backend.
* **JSON** (`produtos_seed.json`) — Dados iniciais (seed) de produtos/itens do restaurante.

## 📁 Estrutura do Projeto (`anossarestaurante_python`)

De acordo com o arquivo `anossarestaurante_python.zip`, a estrutura do projeto contém:

```text
anossarestaurante_python/
├── app.py                  # Aplicação Flask / API e integração com SQLite3
├── produtos_seed.json      # Dados iniciais de produtos para popular o banco
├── requirements.txt        # Dependências Python do projeto
├── runtime.txt             # Versão do runtime Python
├── Procfile                # Comando de inicialização para deploy/produção
├── LEIA-ME.txt             # Notas/instruções anteriores do projeto
├── README.md               # Documentação principal do repositório
└── frontend/
    ├── index.html          # Página principal da interface
    ├── estilos.css         # Folha de estilos
    ├── cardapios.js        # Scripts relacionados aos cardápios
    └── script.js           # Scripts principais do frontend
```

> **Observação sobre o ZIP:** o pacote `anossarestaurante_python.zip` possui os arquivos do projeto na raiz de `anossarestaurante_python/` (e também uma subpasta aninhada `anossarestaurante_python/anossarestaurante_python/`). Ao trabalhar no repositório, utilize a pasta principal `anossarestaurante_python/` como diretório base e evite duplicar arquivos desnecessariamente.

## ⚙️ Pré-requisitos

* **Python** (compatível com o indicado em `runtime.txt`, ex.: Python 3.8+)
* **pip** (gerenciador de pacotes do Python)
* **Git** (para versionamento e envio ao GitHub)

## 🚀 Instalação e Execução

### 1. Extrair e acessar a pasta do projeto
Após extrair o arquivo `anossarestaurante_python.zip`, entre na pasta do projeto:

```bash
cd anossarestaurante_python
```

### 2. Criar e ativar um ambiente virtual
* **Linux / macOS:**
  ```bash
  python3 -m venv venv
  source venv/bin/activate
  ```
* **Windows (CMD / PowerShell):**
  ```bash
  python -m venv venv
  venv\Scripts\activate
  ```

### 3. Instalar as dependências
Instale os pacotes listados em `requirements.txt`:

```bash
pip install -r requirements.txt
```

*(O módulo `sqlite3` faz parte da biblioteca padrão do Python e não requer instalação separada.)*

### 4. Executar a aplicação API / servidor
Inicie o servidor Flask executando `app.py`:

```bash
python app.py
```

*(Caso utilize o servidor definido no `Procfile` ou o CLI do Flask em desenvolvimento, você também pode rodar `flask --app app run --debug`.)*

Após iniciar, abra o navegador no endereço exibido no terminal (geralmente `http://127.0.0.1:5000` ou `http://localhost:5000`).

## 📖 Como Utilizar a Aplicação

1. **Inicialização dos dados**: ao iniciar o `app.py`, o backend utiliza o `sqlite3` para gerenciar o banco local e pode carregar/seedar registros iniciais a partir de `produtos_seed.json` (conforme implementado em `app.py` e detalhado em `LEIA-ME.txt`).
2. **Navegação no frontend**: acesse a interface servida a partir de `frontend/index.html`, estilizada por `frontend/estilos.css`.
3. **Consulta e interação com cardápios**: utilize os recursos de `frontend/cardapios.js` e `frontend/script.js` para visualizar itens, navegar pelos cardápios e interagir com as rotas da API em `app.py`.

## 📤 Como Publicar no GitHub

Na pasta do projeto (`anossarestaurante_python/`), siga os passos abaixo para enviar o `README.md` (e os arquivos do projeto) para o seu repositório no GitHub:

```bash
# 1. Verifique o status do repositório Git
git status

# Caso o repositório local ainda não esteja inicializado ou conectado ao GitHub:
# git init
# git branch -M main
# git remote add origin https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git

# 2. Adicione o README.md (ou todos os arquivos desejados)
git add README.md

# 3. Realize o commit
git commit -m "Atualiza README.md com instruções do projeto A Nossa Restaurante"

# 4. Envie para a branch main no GitHub
git push -u origin main
```

*(Se a sua branch principal for `master`, substitua `main` por `master` no `git push`.)*

# Analisador de Sentimentos

Aplicação web em que você digita uma frase e uma inteligência artificial dá uma nota de 1 a 5 estrelas para o sentimento dela.

## Tecnologias

- **Front-end:** HTML e JavaScript
- **Back-end:** Python com FastAPI
- **IA:** biblioteca `transformers` (Hugging Face) com o modelo `nlptown/bert-base-multilingual-uncased-sentiment`

## Estrutura de pastas

```
projeto/
├── backend/
│   ├── main.py      # API que recebe o texto e consulta a IA
│   └── teste.py     # testa o modelo direto no terminal
├── frontend/
│   ├── index.html   # tela
│   └── script.js    # envia o texto para a API e mostra o resultado
└── README.md
```

## Como funciona

1. Você digita a frase e clica em **Analisar**.
2. O `script.js` envia o texto em JSON, via `POST`, para `http://127.0.0.1:8000/analisar`.
3. O `main.py` passa o texto para o modelo.
4. A API devolve a nota e a confiança, e o JavaScript mostra na tela.

## Como rodar

Você precisa do Python 3 instalado. Os comandos partem da pasta raiz do projeto.

### 1. Criar o ambiente virtual

```bash
python -m venv venv
```

- `python -m venv` executa o módulo `venv`, que já vem com o Python.
- O último `venv` é o nome da pasta que será criada.

O ambiente virtual guarda as bibliotecas só deste projeto, sem misturar com as de outros.

### 2. Ativar o ambiente

Windows (PowerShell):

```bash
venv\Scripts\Activate.ps1
```

Linux ou macOS:

```bash
source venv/bin/activate
```

O nome `(venv)` aparece no começo da linha do terminal quando dá certo.

### 3. Instalar as dependências

```bash
pip install fastapi uvicorn transformers torch
```

- `pip install` baixa e instala bibliotecas.
- `fastapi` cria a API.
- `uvicorn` é o servidor que executa a API.
- `transformers` carrega o modelo de IA.
- `torch` (PyTorch) faz os cálculos do modelo.

### 4. Iniciar a API

```bash
cd backend
uvicorn main:app --reload --port 8000
```

- `cd backend` entra na pasta do back-end.
- `main:app` significa: no arquivo `main.py`, use a variável `app`.
- `--reload` reinicia o servidor quando você salva o código (use só em desenvolvimento).
- `--port 8000` define a porta, a mesma usada no `script.js`.

Na primeira execução o modelo é baixado da internet, então demora mais.

### 5. Abrir o front-end

Em **outro terminal**, na pasta raiz:

```bash
python -m http.server 5500
```

- `http.server` é um servidor simples de arquivos que já vem com o Python.
- `5500` é a porta.

Acesse no navegador: `http://localhost:5500/frontend/index.html`

O servidor é necessário porque o HTML carrega o script pelo caminho `/frontend/script.js`, que parte da raiz do servidor.

## Rotas da API

| Método | Rota | O que faz |
|---|---|---|
| GET | `/` | Confirma que a API está funcionando |
| GET | `/ola` | Rota de teste |
| POST | `/analisar` | Analisa o sentimento de um texto |

Exemplo do corpo enviado para `/analisar`:

```json
{ "texto": "Adorei o produto!" }
```

Formato da resposta (valores ilustrativos):

```json
{
  "texto": "Adorei o produto!",
  "nota": "5 stars",
  "confiante": 0.87,
  "aviso": null
}
```

- `nota`: de `1 star` (muito negativo) a `5 stars` (muito positivo).
- `confiante`: confiança do modelo na nota, de 0 a 1.
- `aviso`: preenchido quando a confiança é menor que 0.5.

A documentação interativa do FastAPI fica em `http://127.0.0.1:8000/docs`.

## Testar só o modelo

Com o ambiente ativado, dentro da pasta `backend`:

```bash
python teste.py
```

## Observação de segurança

A API usa `allow_origins=["*"]`, que permite chamadas de qualquer site. Para publicar o projeto, troque pelo endereço do seu front-end.

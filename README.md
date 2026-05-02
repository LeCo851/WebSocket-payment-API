# 🚀 API de Pagamentos com Pix (Simulação)

Este é um projeto desenvolvido no **Módulo 5 da Formação Python da Rocketseat**. Consiste em uma API construída com **Flask** que simula um sistema completo de pagamentos via Pix. 

A aplicação gera dinamicamente códigos QR para pagamento, gerencia o status no banco de dados, e fornece uma interface de usuário que se atualiza em **tempo real** quando o pagamento é confirmado, graças ao uso de WebSockets.

## 🛠️ Tecnologias Utilizadas

- **Python**
- **Flask** (Framework Web)
- **Flask-SQLAlchemy** (ORM para comunicação com banco de dados SQLite)
- **Flask-SocketIO** (WebSockets para comunicação em tempo real bidirecional)
- **qrcode** e **Pillow** (Geração de imagens de QR Code)
- **pytest** (Testes automatizados)

## ✨ Funcionalidades

- **Criação de Pagamento:** Recebe um valor e gera um identificador único de pagamento no banco de dados, juntamente com um QR Code em imagem (`.png`) para simular o escaneamento do Pix.
- **Visualização de Cobrança:** Renderiza uma página HTML com os detalhes da cobrança e o QR Code gerado.
- **Confirmação de Pagamento:** Um endpoint que simula um Webhook de uma instituição financeira confirmando o pagamento.
- **Atualização em Tempo Real:** Assim que o pagamento é confirmado, o backend emite um evento via WebSocket para atualizar a tela do usuário sem que ele precise recarregar a página.

## 🚀 Como Executar o Projeto Localmente

### 1. Clone o repositório
```bash
git clone <https://github.com/LeCo851/WebSocket-payment-API>
cd <pasta-do-projeto>
```

### 2. Crie e ative um ambiente virtual
No Windows:
```powershell
python -m venv venv
.\venv\Scripts\activate
```
No Linux/macOS:
```bash
python -m venv venv
source venv/bin/activate
```

### 3. Instale as dependências
Como não há um `requirements.txt` mapeado, você pode instalar as dependências manualmente executando:
```bash
pip install Flask Flask-SQLAlchemy Flask-SocketIO qrcode pillow pytest
```
*(Obs: A biblioteca `Pillow` é necessária para salvar a imagem gerada pelo `qrcode`)*

### 4. Crie o diretório de imagens estáticas
Certifique-se de que a pasta de imagens existe antes de rodar o código:
```bash
mkdir -p static/img
```

### 5. Execute a Aplicação
```bash
python app.py
```
O servidor iniciará localmente. Acesse o host `http://127.0.0.1:5000` conforme configurado no projeto.

## 📌 Endpoints da API

### `POST /payments/pix`
Cria um novo pagamento.
- **Corpo (JSON):** `{"value": 150.00}`
- **Retorno:** Confirmação da criação, ID do pagamento no banco, código do banco (UUID) e caminho do QR Code.

### `GET /payments/pix/<payment_id>`
Página HTML para o usuário final visualizar o QR Code do Pix gerado e aguardar o pagamento.

### `GET /payments/pix/qr_code/<file_name>`
Retorna a imagem estática do QR Code gerado em `.png`.

### `POST /payments/pix/confirmation`
Endpoint (Webhook) para confirmar que o Pix foi pago.
- **Corpo (JSON):** `{"bank_payment_id": "uuid-gerado-aqui", "value": 150.00}`

## 🧪 Rodando os Testes
Para executar os testes automatizados da geração do Pix:
```bash
pytest tests/test_pix.py
```
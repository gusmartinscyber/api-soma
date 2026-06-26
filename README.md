# api-soma

API REST com Flask desenvolvida como trabalho do Módulo 2 – Aplicação para ambiente WEB (Bacharelado em Cibersegurança, FEELT/UFU).

O projeto consiste em um servidor Flask que expõe rotas de soma e uma rota protegida, e scripts cliente que consomem essas rotas, demonstrando integração cliente-servidor, métodos HTTP (GET/POST), cabeçalhos personalizados e autenticação via Bearer token.

## Como executar

1. Crie e ative o ambiente virtual:
   ```
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   ```

2. Instale as dependências:
   ```
   pip install flask requests
   ```

3. Inicie o servidor:
   ```
   python servidor.py
   ```

4. Em outro terminal, execute os clientes:
   ```
   python cliente.py       # GET /api/soma
   python cliente_post.py  # POST /api/soma
   python cliente_token.py # GET /api/protegido (Bearer token)
   ```

## Endpoints

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/soma?a=2&b=3` | Soma dois números via query string |
| POST | `/api/soma` | Soma dois números via corpo JSON + header `X-Cliente` |
| GET | `/api/protegido` | Rota protegida por Bearer token |

## Segurança

O token de autenticação está definido no código para fins didáticos. Em produção, deve ser armazenado em variável de ambiente e a comunicação deve usar HTTPS.

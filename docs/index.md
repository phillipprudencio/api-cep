# API de CEP

A API de CEP é um serviço REST desenvolvido com FastAPI que consulta
endereços brasileiros a partir de um CEP. O serviço normaliza o valor recebido
e consulta o ViaCEP, que é uma dependência externa deste projeto.

- Base URL local: `http://localhost:8000`
- Documentação interativa: `http://localhost:8000/docs`
- Esquema OpenAPI: `http://localhost:8000/openapi.json`
- Autenticação: não é necessária
- Serviço externo: [ViaCEP](https://viacep.com.br)

## Executar localmente

Com Python 3.11 ou superior:

```bash
cd plataforma/api-cep
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Com Docker:

```bash
cd plataforma/api-cep
docker build -t api-cep .
docker run --rm -p 8000:8000 api-cep
```

## Endpoint

### Consultar um CEP

```http
GET /cep/{cep}
```

O caminho aceita CEP com ou sem hífen. O valor deve conter exatamente oito
dígitos depois da remoção do hífen e dos espaços nas extremidades.

| Parâmetro | Local | Tipo | Obrigatório | Exemplo |
|---|---|---|---:|---|
| `cep` | Caminho | string | Sim | `01001000` |

## Exemplos de chamada

### cURL

CEP sem hífen:

```bash
curl --fail-with-body \
  --header "Accept: application/json" \
  "http://localhost:8000/cep/01001000"
```

CEP com hífen:

```bash
curl --fail-with-body \
  "http://localhost:8000/cep/01001-000"
```

### JavaScript

```javascript
const cep = "01001-000";

const response = await fetch(
  `http://localhost:8000/cep/${encodeURIComponent(cep)}`
);

const body = await response.json();

if (!response.ok) {
  throw new Error(body.detail ?? `Erro HTTP ${response.status}`);
}

console.log(body);
```

### Python

Usando `httpx`:

```python
import httpx

cep = "01001-000"

with httpx.Client(timeout=10.0) as client:
    response = client.get(f"http://localhost:8000/cep/{cep}")

    if response.status_code == 200:
        print(response.json())
    else:
        print(response.status_code, response.json())
```

## Resposta de sucesso

Status `200 OK`. Os campos enviados pela API são os dados retornados pelo
ViaCEP para o CEP consultado.

```json
{
  "cep": "01001-000",
  "logradouro": "Praça da Sé",
  "complemento": "lado ímpar",
  "unidade": "",
  "bairro": "Sé",
  "localidade": "São Paulo",
  "uf": "SP",
  "estado": "São Paulo",
  "regiao": "Sudeste",
  "ibge": "3550308",
  "gia": "1004",
  "ddd": "11",
  "siafi": "7107"
}
```

Os campos podem variar conforme o conteúdo disponibilizado pelo ViaCEP. Uma
integração não deve depender de campos opcionais sem tratamento de ausência.

## Respostas de erro

Os erros seguem o formato padrão do FastAPI:

```json
{
  "detail": "CEP inválido"
}
```

| Status | Situação | Exemplo de `detail` |
|---:|---|---|
| `400` | CEP não possui oito dígitos numéricos | `CEP inválido` |
| `404` | CEP não existe no ViaCEP | `CEP não encontrado` |
| `502` | ViaCEP não respondeu com HTTP 200 | `Falha ao consultar ViaCEP` |

Falhas de rede para o ViaCEP ou respostas que não sejam JSON podem resultar em
um status HTTP 500 gerado pelo servidor. Os consumidores devem tratar qualquer
status fora da faixa `2xx` e não assumir que `400`, `404` e `502` sejam os
únicos erros possíveis.

## Melhores práticas

### Entrada

- Envie o CEP como texto, nunca como número, para preservar possíveis zeros à
  esquerda.
- Normalize o valor no cliente removendo pontuação, espaços e outros caracteres
  não numéricos antes de armazenar ou enviar.
- Valide o formato antes da chamada para evitar requisições desnecessárias:
  exatamente oito dígitos, por exemplo `01001000`.
- Mantenha o caminho na URL corretamente codificado. O hífen não exige
  codificação especial.
- Não use a API para validar se uma pessoa mora em determinado local; o serviço
  apenas informa dados cadastrais associados ao CEP.

### Consumo

- Configure timeout em todas as chamadas HTTP feitas pelos clientes.
- Considere tentativas limitadas com espera exponencial apenas para falhas
  transitórias, como timeout ou `502`. Não repita automaticamente respostas
  `400` ou `404`.
- Faça cache de resultados positivos quando o CEP tiver baixa variação.
  Recomenda-se também cache curto para respostas `404`, mas não cachear erros
  temporários `502`.
- Valide `response.status` antes de consumir o corpo da resposta.
- Não faça chamada repetida em validação de formulário a cada tecla. Aguarde o
  usuário terminar a edição ou use debounce e cancelamento de requisições.

### Segurança e operação

- Esta API não exige autenticação nem possui um mecanismo de autorização
  configurado. Quando exposta além do ambiente local, coloque-a atrás de um
  gateway ou proxy com autenticação, controle de acesso e rate limiting.
- Use HTTPS no ambiente publicado.
- Não envie dados pessoais desnecessários, pois o endpoint recebe apenas o CEP.
- Adicione logging sem registrar dados sensíveis e inclua identificadores de
  correlação em chamadas distribuídas.
- Monitore taxas de erro `502`, latência da dependência ViaCEP e volume de
  requisições.
- Configure timeout no cliente HTTP da API e health checks antes de publicar em
  produção.

## Limitações atuais

- Não há rate limit implementado pela própria aplicação.
- Não há autenticação ou autorização.
- Não há timeout configurado na chamada interna ao ViaCEP no código atual.
- Não há cache próprio para respostas do ViaCEP.
- Não há endpoint de health check dedicado.
- A API não possui política própria de retry ou circuit breaker.
- Cada requisição cria um novo `httpx.AsyncClient`.

Essas limitações devem ser consideradas em integrações e implantações de
produção. Para um ambiente crítico, elas precisam ser complementadas por
gateway, cache, observabilidade e políticas de resiliência.
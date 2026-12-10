# Desafio 2: relatório

**Aluno(a):** Ana Paula da Silva

## 1. Execução do pipeline

Cole o endereço da execução verde na aba **Actions** (a do commit do endpoint):

**Link:** https://github.com/anasegatelli/mlops-facens/actions/runs/48514805734

| Job | Duração |
|---|---|
| `testes` | 41 s |
| `imagem` |1 m 14 s |

## 2. Imagem publicada

Em **Packages**, abra a imagem e copie o nome e a tag do commit (7 caracteres):

**Imagem:** `ghcr.io/anasegatelli/mlops-facens:9c76328`  

## 3. O endpoint na imagem publicada

Cole a resposta do `curl` do passo 4:

```sql
curl -s -X POST localhost:8000/predict/batch -H "Content-Type: application/json" -d @desafio02/dia.json > /tmp/resp.json && python3 -c 'import json; d=json.load(open("/tmp/resp.json")); print("--- JSON SECAO 3 ---\n" + json.dumps(d, indent=2)); print("\n--- TABELA SECAO 4 ---\nTotal:", d["total"], "| Hora pico:", str(d["cnt"].index(max(d["cnt"])))+"h", "| model_version:", d["model_version"])' && rm -f .env", "| model_version:", d["model_version"])' && rm -f .env
```


```json
{
    "cnt": [
        55,
        29,
        17,
        13,
        11,
        41,
        173,
        486,
        707,
        340,
        206,
        228,
        296,
        271,
        253,
        278,
        451,
        871,
        851,
        607,
        447,
        328,
        251,
        163
    ],
    "total": 7373,
    "model_version": "6"
}
```

## 4. Complete a tabela

| | Valor | 
|---|---|
| Total previsto para 15/08/2012 | 7373|
| Hora com mais aluguéis previstos | 17h |
| `model_version` |6|
| | |

Evidência dos testes

![alt text](image.png)

Houve falha na esteira e foi necessário alterar a opção de permissão para que a esteira funcionasse sem erros:
* ativada a opção de leitura e escrita

![alt text](image-1.png)

Por isso o commit do CI.yml para normalizar a esteira CI:

![alt text](image-2.png)


![alt text](image-3.png)
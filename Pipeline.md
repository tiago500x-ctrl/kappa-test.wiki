# Pipeline

## Fluxo

```text
Catálogo IceCube → validação ┐
                            ├→ cruzamento / linha de visada → tabela final → MLE → validação
Catálogo de plasma → validação┘
```

## Estrutura esperada

```text
kappa-test/
├── config.yaml
├── run_pipeline.py
├── requirements.txt
├── data/
│   ├── raw/
│   └── processed/
├── outputs/
├── src/
└── tests/
```

## Execução

```bash
python run_pipeline.py --config config.yaml --skip-download
```

Remova `--skip-download` somente após configurar URLs públicas diretas no `config.yaml`.

## Saídas

- `data/processed/merged.csv`
- `outputs/results.json`
- `outputs/profile_likelihood.png`

## Validações mínimas

- colunas obrigatórias e unidades;
- RA em $[0,360]$ e DEC em $[-90,90]$;
- energia e expectativas não negativas;
- distância angular do pareamento;
- convergência do otimizador;
- testes de recuperação por injeção;
- análise de resíduos e cobertura estatística.

# Resultados

> Todos os resultados desta página são **sintéticos**. Nenhum dado real do IceCube ou de FRBs foi usado — o `config.yaml` do [[Pipeline|real_data_pipeline]] ainda tem URLs placeholder. Ver [[Real-Data-Analysis|Análise com dados reais]] e as [issues da Fase 2](https://github.com/tiago500x-ctrl/kappa-test/milestone/1) para o que falta.

## 1. Protótipo simples (`kappa_test.py` / `mle_full_analysis.py`)

Ajuste MLE direto (A, κ, η_eff, η_plasma), sem crossmatch angular nem redshift — 1.000 fontes sintéticas geradas diretamente com o modelo gerador.

| Quantidade | Valor |
|---|---:|
| Fontes | 1.000 |
| $\kappa_{\mathrm{true}}$ | 0.0600 |
| $\widehat{\kappa}$ | 0.0773 |
| IC 95% (perfil de verossimilhança) | [0.050, 0.127] |
| significância | 9.60 σ |

## 2. Pipeline completa v2 (`real_data_pipeline/`)

Mesmo tipo de hipótese, mas exercitando o pipeline completo: crossmatch angular + redshift entre catálogo de "neutrinos" e catálogo de "plasma/FRB" sintéticos, bootstrap não paramétrico, calibração nula empírica (parametric bootstrap sob H0) e consistência por subgrupo de energia/hemisfério. Gerado por `scripts/generate_synthetic.py` com $\kappa_{\mathrm{true}}=0.06$; 400 fontes sobreviveram ao crossmatch (de 400 geradas).

| Quantidade | Valor |
|---|---:|
| Fontes (pós-crossmatch) | 400 |
| $\kappa_{\mathrm{true}}$ | 0.0600 |
| $\widehat{\kappa}$ | 0.0761 |
| TS | 73.52 |
| significância assintótica (Wilks/Chernoff) | 8.57 σ |
| valor-p empírico (calibração nula, 1000 pseudo-exp.) | < 0.001 (0/1000 réplicas sob H0 alcançaram TS≥73.52) |
| IC 95% perfilado (assintótico) | [0.050, 0.117] |
| IC 95% bootstrap (percentil, 500 réplicas) | [0.058, 0.099] |

### Perfil de verossimilhança

![Perfil de verossimilhança para κ, mostrando o mínimo em κ̂=0.076, o limiar de 95% (Δ=3.84) e o valor verdadeiro injetado](profile_likelihood.png)

*Δ(-2 ln L) em função de κ. A linha tracejada cinza marca o limiar assintótico de 95% (χ²₁); a curva cruza esse limiar perto de κ=0.05 e κ=0.117, definindo o IC perfilado.*

### Estabilidade do estimador (bootstrap)

![Histograma da distribuição bootstrap de κ̂ ao longo de 500 reamostragens, com o IC 95% percentil destacado](bootstrap_distribution.png)

*Reamostragem com reposição das 400 fontes, 500 réplicas. A distribuição é aproximadamente simétrica em torno de κ̂, sem cauda longa nem bimodalidade — sinal de que o estimador é estável nesta amostra sintética.*

### Calibração nula

![Histograma da distribuição de TS sob H0 em 1000 pseudo-experimentos, com o TS observado marcado bem à direita da distribuição](null_calibration.png)

*Pseudo-dados gerados por Poisson a partir do melhor ajuste **sob H0** (κ=0) — não do ajuste livre, que enviesaria a calibração (ver correção aplicada em `inference.py::expected_under_null`). Nenhuma das 1000 réplicas nulas chega perto do TS observado (73.5); a maior parte da massa fica abaixo de TS≈5, como esperado pela mistura de Chernoff ½χ²₀+½χ²₁.*

### Consistência entre subgrupos

![Gráfico de pontos com barras de erro mostrando κ̂ e IC 95% para cada faixa de energia e cada hemisfério, comparados ao κ̂ da amostra completa](subgroups_consistency.png)

*κ̂ por faixa de energia (10–100, 100–1000, >1000 TeV) e por hemisfério (norte/sul). Todos os subgrupos são compatíveis entre si e com o κ̂ da amostra completa (linha vermelha) dentro do IC — não há indício de que o "sinal" venha de um subconjunto específico, o que seria sinal de artefato/seleção.*

## 2.1 Calibração nula de alta resolução (10.000 pseudo-experimentos)

Repetição da calibração nula com `null_simulations: 10000` (era 1000), para resolução empírica de p-value ~1/10001 ≈ 1e-4. Resultado: **0 em 10.000** réplicas sob H0 alcançaram TS≥73.52 → `p_empirical_null < 1e-4`, consistente com o p-value assintótico (4.98e-18, abaixo da resolução empírica possível com qualquer número razoável de simulações).

## 2.2 Estudo de injeção: viés, cobertura e poder estatístico

Para κ_true = 0.00, 0.01, ..., 0.10 (passo 0.01), 200 réplicas independentes cada (mesmo desenho de 400 fontes, só a contagem Poisson muda) — `real_data_pipeline/scripts/injection_study.py`, resultados completos em `results/injection/`.

![Gráfico de recuperação: κ̂ médio vs κ verdadeiro, com barra de erro (desvio padrão), próximo da diagonal y=x em toda a faixa](injection_recovery.png)

*Viés desprezível (<0.0016 em módulo) em toda a faixa testada — o estimador não é sistematicamente enviesado para cima nem para baixo.*

![Gráfico de cobertura empírica do IC 95% vs κ verdadeiro, mostrando quedas para 0.59, 0.73 e 0.69 em κ=0.01, 0.02 e 0.03](injection_coverage.png)

*Achado importante: a cobertura do IC 95% perfilado (threshold de Wilks, Δ=3.84) **cai para ~60-73%** justamente na região intermediária κ∈[0.01,0.03] — nem na fronteira exata (κ=0, onde a mistura de Chernoff já é tratada corretamente, cobertura 95.5%) nem longe dela (κ≥0.04, cobertura 94.5-100%). Documentado em [issue #19](https://github.com/tiago500x-ctrl/kappa-test/issues/19) — provável necessidade de intervalos à la Feldman-Cousins ou calibração do threshold por Monte Carlo nessa região.*

![Curva de poder estatístico P(detectar) vs κ verdadeiro, para limiares de 3σ e 5σ](injection_power.png)

*Com 400 fontes e esta configuração de ruído/fundo: **50% de poder para descoberta (5σ) em κ≈0.039**, 90% de poder em κ≈0.053. Para evidência (3σ), 50% de poder já em κ≈0.023. Isso define a sensibilidade mínima desta configuração — um κ verdadeiro abaixo de ~0.02 provavelmente não seria detectado mesmo que existisse.*

## 3. Dados reais

Ainda não analisados neste repositório — ver [[Real-Data-Analysis|Análise com dados reais]] e o [milestone da Fase 2](https://github.com/tiago500x-ctrl/kappa-test/milestone/1).

## Como reportar

Para cada análise, registrar:

- versão e DOI da liberação de dados;
- cortes e unidades;
- modelo de sinal e fundo;
- parâmetros nuisance e priors/constraints;
- $\widehat{\kappa}$ e intervalo (perfilado **e** bootstrap);
- TS, valor-p assintótico **e** valor-p empírico calibrado;
- consistência por subgrupo (energia, direção);
- código, versão da pipeline e sementes aleatórias.

# Análise com dados reais

## Primeira coleta real: ICECAT-1 (2026-10-07)

348 eventos reais de alerta IceCube (2011–2023), catálogo [ICECAT-1](https://doi.org/10.7910/DVN/SCRUCD) (CC0, DOI 10.7910/DVN/SCRUCD) — ver [[Data-Sources|Fontes de dados]] e `DATA_PROVENANCE.md` no repositório para citação completa e SHA256.

> **Isto é só uma inspeção descritiva dos dados reais — nenhum ajuste de κ foi feito aqui.** ICECAT-1 é uma amostra de eventos individuais de alta confiança (triggered), não um catálogo de contagens por fonte fixa; não se encaixa diretamente no `fit_model` sem antes decidir uma estratégia de agregação/peso (ver `DATA_PROVENANCE.md`). O lado do plasma (FRB/DM) continua 100% pendente.

![Mapa celeste (projeção Aitoff) dos 348 eventos reais do ICECAT-1, coloridos por tipo de alerta](icecat1_skymap.png)

*Posições reais dos 348 eventos, por classe de alerta (`gfu`=track "gold followup", `ehe`=extremely high energy, `hese`=high-energy starting event; gold=maior pureza, bronze=segunda prioridade). A concentração perto de DEC≈0° reflete a sensibilidade angular do detector (próximo ao horizonte para tracks), não uma distribuição astrofísica real.*

![Histograma da distribuição de energia (escala log) dos 348 eventos reais](icecat1_energy.png)

*Energia mais provável por evento (TeV), assumindo espectro astrofísico E^-2.19. Concentração em ~100–300 TeV, com cauda até ~20 PeV (eventos EHE).*

![Dispersão de SIGNAL (probabilidade de origem astrofísica) vs FAR (taxa de fundo), colorida por energia](icecat1_signal_far.png)

*Cada evento tem uma probabilidade individual de origem astrofísica (`SIGNAL`) já calculada pela colaboração IceCube, decrescente com FAR (taxa de fundo esperada) como esperado — eventos mais "limpos" (FAR baixo) tendem a SIGNAL mais alto.*

## Plano

1. Selecionar uma liberação pública documentada do IceCube.
2. Reproduzir a seleção e a resposta do detector.
3. Construir $C_p$ por linha de visada com dados de FRBs e mapas complementares.
4. Propagar incertezas e covariâncias.
5. Ajustar H0 e H1 com likelihood perfilada.
6. Calibrar TS com Monte Carlo.
7. Fazer testes cegos e controles nulos.

## Controles essenciais

- embaralhamento de RA;
- regiões controle de baixa coluna;
- divisão norte/sul;
- divisão por energia e classe de evento;
- remoção de fontes dominantes;
- modelos alternativos de fundo;
- diferentes reconstruções de plasma.

## Possíveis conclusões

- $\kappa$ compatível com zero: reportar limite superior;
- excesso instável: provável sistemática ou viés de seleção;
- excesso robusto: exigir replicação independente antes de interpretação como nova física.

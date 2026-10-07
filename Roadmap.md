# Roadmap

Cada item aberto tem uma issue correspondente — veja a [lista completa de issues](https://github.com/tiago500x-ctrl/kappa-test/issues) e os [milestones por fase](https://github.com/tiago500x-ctrl/kappa-test/milestones).

## Fase 1 — Protótipo

- [x] hipótese fenomenológica;
- [x] gerador sintético;
- [x] likelihood Poissoniana;
- [x] nuisances globais;
- [x] perfil de verossimilhança.

## Fase 2 — Dados públicos

> Atualizado em 2026-10-07: ver **Milestone 3 — Event-Based Real Analysis** abaixo, que concentra o trabalho de dados reais mais recente. [ICECAT-1](https://doi.org/10.7910/DVN/SCRUCD) (348 eventos reais) e [CHIME/FRB Catalog 1](https://doi.org/10.26093/cds/vizier.22570059) (600 bursts reais) já importados e cruzados — ver [[Real-Data-Analysis]].

- [ ] [selecionar release do IceCube](https://github.com/tiago500x-ctrl/kappa-test/issues/1) — parcial: ICECAT-1 é eventos individuais, não contagens por fonte fixa; falta um release tipo point-source search binado para o `fit_model` como está;
- [ ] [registrar proveniência e licença](https://github.com/tiago500x-ctrl/kappa-test/issues/2) — **feito para IceCube e FRB** (DATA_PROVENANCE.md completo), mantida aberta só por formalidade de revisão final;
- [x] ~~importar catálogo FRB~~ — feito, ver Milestone 3 (issue #20, fechada);
- [ ] [corrigir DM galáctica e do halo](https://github.com/tiago500x-ctrl/kappa-test/issues/4) — parcial: galáctica (disco) corrigida via NE2001/YMW16; halo ainda misturado no "excesso";
- [x] ~~construir tabela cruzada reproduzível~~ — feito, `scripts/build_exploratory_crossmatch.py` (issue #5, fechada).

### Milestone 3 — Event-Based Real Analysis

Importar ICECAT-1 + FRBs reais, construir Cp observacional, tabela exploratória (sem ajustar κ). Ver [milestone completo](https://github.com/tiago500x-ctrl/kappa-test/milestone/5) e [[Real-Data-Analysis]].

- [x] importar ICECAT-1 (348 eventos reais) — issue #1 nota acima;
- [x] [importar catálogo real de FRBs](https://github.com/tiago500x-ctrl/kappa-test/issues/20) — CHIME/FRB Catalog 1;
- [ ] [construir (ra,dec,z) → Cp observacional](https://github.com/tiago500x-ctrl/kappa-test/issues/21) — só nearest-neighbor por enquanto, **achado:** separação mediana (5.1°) consistente com coincidência geométrica pura, não associação física;
- [x] [tabela exploratória Evento/Energia/FAR/Cp](https://github.com/tiago500x-ctrl/kappa-test/issues/22) — correlações essencialmente nulas;
- [ ] [likelihood por evento](https://github.com/tiago500x-ctrl/kappa-test/issues/23) — pausada até #21 melhorar (não ajustar ruído).

## Fase 3 — Estatística

- [x] Monte Carlo sob H0 — `calibrate_null`, agora com 10.000 simulações (resolução de p-value ~1e-4);
- [x] cobertura dos intervalos — estudo de injeção feito (κ=0.00..0.10 x 200 réplicas), **achou subcobertura real perto da fronteira** (59-73% em vez de 95% para κ∈[0.01,0.03]); correção rastreada em [issue #19](https://github.com/tiago500x-ctrl/kappa-test/issues/19);
- [ ] [nuisances correlacionados](https://github.com/tiago500x-ctrl/kappa-test/issues/7);
- [ ] [matriz de resposta em energia e direção](https://github.com/tiago500x-ctrl/kappa-test/issues/8);
- [ ] [validação cega](https://github.com/tiago500x-ctrl/kappa-test/issues/9).

## Fase 4 — Robustez

- [ ] [reconstruções alternativas de plasma](https://github.com/tiago500x-ctrl/kappa-test/issues/10);
- [x] testes por energia e hemisfério — implementado em `real_data_pipeline/src/robustness.py::subgroup_fits`;
- [ ] [análise leave-one-out](https://github.com/tiago500x-ctrl/kappa-test/issues/11);
- [ ] [replicação independente](https://github.com/tiago500x-ctrl/kappa-test/issues/12).

## Fase 5 — Divulgação

- [ ] [relatório técnico](https://github.com/tiago500x-ctrl/kappa-test/issues/13);
- [ ] [pacote de reprodução](https://github.com/tiago500x-ctrl/kappa-test/issues/14);
- [ ] [preprint somente após revisão metodológica](https://github.com/tiago500x-ctrl/kappa-test/issues/15).

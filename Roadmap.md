# Roadmap

Cada item aberto tem uma issue correspondente — veja a [lista completa de issues](https://github.com/tiago500x-ctrl/kappa-test/issues) e os [milestones por fase](https://github.com/tiago500x-ctrl/kappa-test/milestones).

## Fase 1 — Protótipo

- [x] hipótese fenomenológica;
- [x] gerador sintético;
- [x] likelihood Poissoniana;
- [x] nuisances globais;
- [x] perfil de verossimilhança.

## Fase 2 — Dados públicos

> Progresso parcial em 2026-10-07: [ICECAT-1](https://doi.org/10.7910/DVN/SCRUCD) (348 eventos reais de alerta, CC0) coletado e documentado — ver [[Real-Data-Analysis]]. Não fecha as issues abaixo: é uma amostra de eventos individuais, não um catálogo de contagens por fonte fixa utilizável direto no `fit_model`; e o lado do plasma/FRB continua em 0%.

- [ ] [selecionar release do IceCube](https://github.com/tiago500x-ctrl/kappa-test/issues/1) — parcial, ver nota acima;
- [ ] [registrar proveniência e licença](https://github.com/tiago500x-ctrl/kappa-test/issues/2) — parcial (IceCube feito, plasma pendente);
- [ ] [importar catálogo FRB](https://github.com/tiago500x-ctrl/kappa-test/issues/3);
- [ ] [corrigir DM galáctica e do halo](https://github.com/tiago500x-ctrl/kappa-test/issues/4);
- [ ] [construir tabela cruzada reproduzível](https://github.com/tiago500x-ctrl/kappa-test/issues/5).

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

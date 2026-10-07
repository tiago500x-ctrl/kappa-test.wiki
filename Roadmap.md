# Roadmap

Cada item aberto tem uma issue correspondente — veja a [lista completa de issues](https://github.com/tiago500x-ctrl/kappa-test/issues) e os [milestones por fase](https://github.com/tiago500x-ctrl/kappa-test/milestones).

## Fase 1 — Protótipo

- [x] hipótese fenomenológica;
- [x] gerador sintético;
- [x] likelihood Poissoniana;
- [x] nuisances globais;
- [x] perfil de verossimilhança.

## Fase 2 — Dados públicos

- [ ] [selecionar release do IceCube](https://github.com/tiago500x-ctrl/kappa-test/issues/1);
- [ ] [registrar proveniência e licença](https://github.com/tiago500x-ctrl/kappa-test/issues/2);
- [ ] [importar catálogo FRB](https://github.com/tiago500x-ctrl/kappa-test/issues/3);
- [ ] [corrigir DM galáctica e do halo](https://github.com/tiago500x-ctrl/kappa-test/issues/4);
- [ ] [construir tabela cruzada reproduzível](https://github.com/tiago500x-ctrl/kappa-test/issues/5).

## Fase 3 — Estatística

- [x] Monte Carlo sob H0 — implementado em `real_data_pipeline/src/robustness.py::calibrate_null` (parametric bootstrap sob H0, com correção do viés de normalização);
- [ ] [cobertura dos intervalos](https://github.com/tiago500x-ctrl/kappa-test/issues/6);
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

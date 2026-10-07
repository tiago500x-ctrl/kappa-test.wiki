# Kappa Test

Investigação exploratória de uma possível atenuação adicional de neutrinos associada à coluna de plasma atravessada.

> **Status científico:** hipótese fenomenológica e não estabelecida. O Modelo Padrão não prevê uma atração de neutrinos por plasma. Os resultados atuais do projeto são baseados em dados sintéticos e servem para validar o método estatístico.

## Hipótese de trabalho

$$
\Phi_{\mathrm{obs}} = \Phi_0\,e^{-\kappa C_p}
$$

- $\Phi_{\mathrm{obs}}$: fluxo observado;
- $\Phi_0$: fluxo esperado sem o termo adicional;
- $C_p$: coluna de plasma ao longo da linha de visada;
- $\kappa$: coeficiente efetivo de atenuação.

## Navegação

- [[Theory|Teoria]]
- [[Statistical-Model|Modelo estatístico]]
- [[Pipeline|Pipeline]]
- [[Data-Sources|Fontes de dados]]
- [[Synthetic-Validation|Validação sintética]]
- [[Real-Data-Analysis|Análise com dados reais]]
- [[Results|Resultados]]
- [[Roadmap]]
- [[References|Referências]]

## Hipóteses estatísticas

- **H0:** $\kappa=0$ — sem atenuação adicional.
- **H1:** $\kappa>0$ — atenuação adicional correlacionada com $C_p$.

## Execução rápida

```bash
pip install -r requirements.txt
python run_pipeline.py --config config.yaml --skip-download
```

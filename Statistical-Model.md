# Modelo estatístico

## Contagens

Para cada fonte ou bin $i$:

$$
N_i\sim\operatorname{Poisson}(\mu_i)
$$

com

$$
\mu_i=b_i+A\,s_i\,\eta_{\mathrm{eff}}\exp(-\kappa\eta_p C_{p,i}).
$$

| Parâmetro | Descrição |
|---|---|
| $N_i$ | contagem observada |
| $b_i$ | fundo previsto |
| $s_i$ | sinal previsto |
| $A$ | normalização global |
| $\kappa$ | coeficiente de atenuação |
| $\eta_{\mathrm{eff}}$ | nuisance de eficiência |
| $\eta_p$ | nuisance da escala de plasma |

## Restrições sistemáticas

Os parâmetros nuisance podem receber penalizações gaussianas:

$$
-2\ln L_{\mathrm{sist}}=
\left(\frac{\eta_{\mathrm{eff}}-1}{\sigma_{\mathrm{eff}}}\right)^2+
\left(\frac{\eta_p-1}{\sigma_p}\right)^2.
$$

## Razão de verossimilhanças

$$
TS=2\left[\ln L(\widehat{\kappa},\widehat{\theta})-\ln L(\kappa=0,\widehat{\widehat{\theta}})\right].
$$

Como $\kappa\ge0$ está na fronteira, a calibração assintótica deve considerar a mistura de Chernoff; simulações Monte Carlo são preferíveis em amostras pequenas.

## Critérios usuais

- $3\sigma$: evidência indicativa;
- $5\sigma$: limiar convencional de descoberta;
- sempre reportar intervalo de confiança ou limite superior.

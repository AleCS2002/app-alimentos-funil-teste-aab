# App de alimentos: onde os usuários param e a nova fonte muda isso?

Análise dos logs do aplicativo de uma startup de produtos alimentícios para mapear o funil até a compra e avaliar, com um teste A/A/B, o efeito de uma nova fonte. Projeto do bootcamp de Análise de Dados da TripleTen.

## Principais resultados
- A maior perda está entre a tela principal (**7.419** usuários) e a de ofertas (**4.593**, ou **61,9%** da anterior).
- Os usuários com pagamento concluído (**3.539**) equivalem a **47,7%** dos que viram a tela principal.
- **Nenhum dos 16 testes** encontrou diferença significativa; o menor p-valor foi **0,0784**.
- No pagamento, a proporção foi de **46,6%** com a nova fonte e **47,2%** nos controles combinados (p = **0,60**).

## Dados
| Arquivo | Conteúdo |
|---|---|
| `logs_exp_us.csv` | 244.126 registros de eventos, separados por tabulação: evento (`EventName`), usuário (`DeviceIDHash`), horário (`EventTimestamp`) e grupo (`ExpId`: 246 e 247 = controle, 248 = nova fonte) |

## Metodologia
1. **Preparação:** renomeação das colunas, conversão de horários e grupos e remoção de 413 duplicatas.
2. **Recorte:** uso apenas de 01 a 07/08/2019, pois os dias anteriores estão incompletos. Restaram 240.887 eventos e 7.534 usuários.
3. **Funil:** contagem de usuários únicos em cada uma das quatro telas. O evento `Tutorial` ficou de fora por ser tratado como opcional.
4. **Teste A/A/B:** teste z de proporções em cada tela, comparando A1×A2, A1×B, A2×B e A1+A2×B, com α de 1% e correção de Bonferroni (0,01/16 = 0,000625).

## Resultados
![Usuários únicos por tela do aplicativo](images/funil_usuarios.png)

| Tela | Usuários | % do total | Razão sobre a tela anterior |
|---|---|---|---|
| Principal | 7.419 | 98,5% | |
| Ofertas | 4.593 | 61,0% | 61,9% |
| Carrinho | 3.734 | 49,6% | 81,3% |
| Pagamento concluído | 3.539 | 47,0% | 94,8% |

As razões comparam totais de usuários por tela e não garantem que cada pessoa tenha seguido essa ordem.

### Testes de hipóteses

H0: a proporção de usuários que viram a tela é igual nos dois grupos comparados. H1: as proporções são diferentes.

Grupos: A1 = 2.484 usuários, A2 = 2.513, B = 2.537.

| Tela | A1 | A2 | B | p A1×A2 | p A1×B | p A2×B | p A1+A2×B |
|---|---|---|---|---|---|---|---|
| Principal | 98,6% | 98,5% | 98,3% | 0,757 | 0,295 | 0,459 | 0,294 |
| Ofertas | 62,1% | 60,5% | 60,3% | 0,248 | 0,208 | 0,920 | 0,434 |
| Carrinho | 51,0% | 49,3% | 48,5% | 0,229 | 0,078 | 0,579 | 0,182 |
| Pagamento | 48,3% | 46,1% | 46,6% | 0,115 | 0,212 | 0,737 | 0,600 |

Em nenhuma comparação a hipótese nula foi rejeitada.

## Conclusão
- **Priorizar a passagem da tela principal para a de ofertas**, onde está a maior perda.
- **A nova fonte pode ser adotada se houver outro motivo para isso**, como decisão de design: o teste não detectou efeito no funil, nem positivo nem negativo. Convém acompanhar a conversão após a mudança.

## Limitações
- O período analisado tem apenas 7 dias.
- Não detectar diferença não prova que os grupos sejam iguais. No pagamento, o intervalo de confiança de 95% para B menos controles vai de cerca de -3,0 a +1,8 pontos percentuais.
- O funil não considera a ordem dos eventos de cada usuário.

## Próximos passos
Repetir o teste A/A/B com uma janela maior, definindo antes o tamanho da amostra, e reconstruir o funil respeitando a ordem dos eventos de cada usuário.

## Tecnologias
Python · pandas · Matplotlib · Seaborn · Plotly · statsmodels · Jupyter Notebook

## Como executar
```bash
pip install -r requirements.txt
jupyter notebook analise_funil_teste_aab.ipynb
```

Execute os comandos na pasta raiz do repositório, onde também deve ficar `logs_exp_us.csv`.

## Autor
**Alexandre de Carvalho Silva** · [GitHub](https://github.com/AleCS2002)

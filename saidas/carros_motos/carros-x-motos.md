# Carros × motos: por que quem está de moto morre mais?

**Entre as pessoas envolvidas em acidentes nas rodovias federais, quem está de moto morre cerca de 2 vezes mais que quem está de carro, e sai morto ou gravemente ferido cerca de 3 vezes mais.** Nenhum dos fatores que a base permite testar explica essa diferença.

Análise completa no notebook [04-carros-x-motos.ipynb](../notebooks/04-carros-x-motos.ipynb).

## Como ler

- **Dados:** [Dados Abertos da PRF](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf), acidentes em rodovias federais, janeiro a novembro de 2025 e de 2026.
- **Carro:** automóvel, caminhonete, camioneta e utilitário. **Moto:** motocicleta, motoneta e ciclomotor.
- **Medida:** parte dos condutores e passageiros envolvidos que morreu.
- **Razão:** percentual da moto dividido pelo do carro.

## 1. O tamanho da diferença

| | Carro | Moto |
|---|---|---|
| Ocupantes envolvidos | 168.429 | 78.893 |
| Mortos | 3.784 | 3.832 |
| % que morre | 2,2% | 4,9% |
| % morto ou ferido grave | 9,2% | 27,7% |

Há menos da metade das pessoas em motos e, mesmo assim, o número de mortos é parecido. Comparando só condutores, a diferença aumenta (5,2% contra 2,1%).

![Percentual de mortos e de mortos ou feridos graves, carro e moto](carros-x-motos-1-gravidade.png)

## 2. Contra quem

| Acidente com | Carro | Moto |
|---|---|---|
| Veículo pesado | 6,6% | 16,8% |
| Carro | 1,5% | 3,6% |
| Nenhum outro veículo | 1,9% | 3,1% |

O veículo pesado é o pior adversário para os dois. Ele não explica a diferença, porque a moto bate **menos** em pesados que o carro: com os mesmos adversários do carro, a moto passaria de 4,9% para 5,6% de mortos.

Nos 29.808 acidentes com carro e moto juntos e sem veículo pesado, morreram 1.304 ocupantes de moto e 24 de carro.

![Percentual de mortos conforme o outro veículo do acidente](carros-x-motos-2-adversario.png)

*No gráfico, "outros" reúne bicicletas, tratores, carroças e veículos sem tipo informado.*

## 3. Quando

A diferença cresce à noite. Às 4h morrem 16,3% dos ocupantes de moto e 4,2% dos de carro; às 7h, 2,4% e 1,6%. No domingo a razão é 3,0, contra cerca de 1,9 de terça a sexta. O quadro se repete em 2025 e 2026.

![Ocupantes e percentual de mortos por hora do dia](carros-x-motos-3-hora.png)

## 4. Onde

| Região | Carro | Moto | Razão |
|---|---|---|---|
| Norte | 3,2% | 7,9% | 2,5 |
| Nordeste | 2,8% | 7,6% | 2,7 |
| Centro-Oeste | 2,9% | 5,0% | 1,7 |
| Sudeste | 1,6% | 3,2% | 2,0 |
| Sul | 2,1% | 3,1% | 1,5 |

Norte e Nordeste continuam na frente mesmo comparando só pista simples em zona rural. Entre os estados, Maranhão (16,1% na moto) e Pará (14,3%) têm os piores resultados.

![Percentual de mortos por região](carros-x-motos-4-regiao.png)

## 5. O que explica a diferença

Refizemos a conta da moto como se ela tivesse a mesma distribuição dos carros em cada fator. Se o fator explicasse a diferença, o percentual da moto cairia até perto do carro.

| Fator igualado | % de mortos na moto | Ajustado |
|---|---|---|
| Sexo | 5,0% | 4,7% |
| Condutor ou passageiro | 4,9% | 4,6% |
| Estado | 4,9% | 4,6% |
| Idade | 5,0% | 5,9% |
| Adversário | 4,9% | 5,6% |
| Causa | 4,9% | 5,9% |
| Tipo de pista | 4,9% | 5,3% |
| Zona urbana ou rural | 4,9% | 5,7% |
| Hora | 4,9% | 5,3% |
| Adversário, pista e fase do dia juntos | 4,9% | 6,3% |

Nas linhas de sexo e idade, registros sem a informação ficam fora, por isso o valor de partida é 5,0%.

A explicação mais provável é a falta de proteção de quem está na moto. **É uma hipótese:** a base não mede isso.

## Limites

- Não há frota nem tráfego: os números medem a gravidade do acidente registrado, não a chance de se acidentar.
- Quedas leves de moto e batidas leves de carro podem não ser registradas na mesma proporção.
- Não há dado de capacete, cinto ou velocidade.
- A causa é o julgamento de quem registrou, e a base usada guarda só a principal.
- O dicionário da PRF não diz se mortes ocorridas depois do atendimento entram na contagem.
- Só rodovias federais. As diferenças são associações, não prova de causa.
- Estados com menos de 500 ocupantes de um dos grupos ficaram fora da comparação.

## Próximas perguntas

1. O que há de diferente no Norte e no Nordeste? Exige dados externos, como a frota por estado.
2. Em quais trechos se concentram as mortes de motociclistas?
3. Por que a diferença é grande entre condutores e pequena entre passageiros?

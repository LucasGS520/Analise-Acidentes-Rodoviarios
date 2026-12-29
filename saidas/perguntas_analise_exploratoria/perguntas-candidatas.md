# Acidentes em rodovias federais: o que vale investigar?

Problemas, hipóteses e perguntas levantados no [panorama](../notebooks/03-panorama.ipynb) dos dados da PRF, de janeiro a novembro de 2025 e de 2026.

**Nenhuma hipótese abaixo foi testada.** A prioridade combina o peso do problema com a possibilidade de estudá-lo com esta base.

| # | Prioridade | Problema observado | Hipótese | Pergunta | Como investigar | Limite |
|---|---|---|---|---|---|---|
| 1 | Alta | Pista simples: 48% dos acidentes, 68% dos mortos | Favorece colisão frontal, contramão e ultrapassagem | Quanto da gravidade da pista simples vem das colisões frontais? | `tipo_pista` × `tipo_acidente` e `causa_acidente` | Sem volume de tráfego |
| 2 | Alta | Motocicleta: 32% dos mortos | O corpo desprotegido pesa, e a moto é mais presente em alguns estados | Onde, quando e como os motociclistas morrem? | `pessoa` por `id`, com UF, hora e tipo | Sem a frota de motos |
| 3 | Alta | Pedestres: 15% dos mortos, 27% dos envolvidos morrem | Falta travessia em trechos urbanos e há pouca visibilidade à noite | Onde e quando os pedestres são atropelados? | `uso_solo`, `fase_dia`, trechos e causas de pedestre | A base não diz se há passarela ou iluminação |
| 4 | Alta | Noite e amanhecer têm o dobro da proporção com morte | A mistura de tipos, causas e vítimas muda à noite | O que muda entre os acidentes da noite e do dia? | `fase_dia` × tipo, causa e pedestre, dentro de cada zona | Sem tráfego por hora |
| 5 | Alta | Norte e Nordeste têm o dobro da proporção com morte | Há mais pista simples e motos, ou menos acidentes leves registrados | A diferença se mantém comparando vias e veículos parecidos? | UF × `tipo_pista` e veículo | O sub-registro não é medível com esta base |
| 6 | Média | 60 anos ou mais: maior proporção de mortos | Fragilidade física, ou mais idosos entre os pedestres | A idade pesa em qualquer tipo de envolvimento? | `faixa_etaria` × `tipo_envolvido` | 9% sem idade |
| 7 | Média | 2026 teve 141 mortos a mais | Acompanha a alta de acidentes, sem um foco único | Algum grupo cresceu acima dos outros? | 2025 × 2026 por veículo, tipo e UF | Só dois anos |
| 8 | Média | Um em cada dez trechos de 10 km reúne 56% dos acidentes | São trechos urbanos, de muito movimento e batidas leves | Os trechos críticos se repetem nos dois anos? | UF, `br`, `km` por ano | Sem tráfego e sem extensão da malha |
| 9 | Média | Álcool e sono aparecem pouco entre os mortos | A causa principal esconde fatores que vêm junto | Olhando todas as causas, o peso deles muda? | `pessoa_todas_causas`, contando cada acidente uma vez | Causa é julgamento de quem registrou |
| 10 | Baixa | Sábado e domingo são mais graves | Repetem o padrão da noite, somado a viagens de lazer | O fim de semana continua mais grave na mesma faixa de hora? Feriados pesam? | `dia_semana` × hora; calendário de feriados | O calendário vem de fora da base |
| 11 | Baixa | Neblina e ponte têm cerca de 11% com morte | Pouca visibilidade e falta de espaço para desviar | Esses casos se concentram em poucos trechos? | Trechos com `condicao_metereologica` e `tracado_via` | Poucos casos |
| 12 | Baixa | Picos de mortes em maio de 2025 e janeiro de 2026 | Acidentes com muitas vítimas ou feriados | Os picos somem sem os maiores acidentes? | Mortos por mês e por acidente | Janela curta |

**Limites que valem para todas:** só rodovias federais; a base não tem volume de tráfego, então mede a gravidade do que aconteceu e não o risco; dezembro ficou fora; diferença entre grupos é associação, não causa.

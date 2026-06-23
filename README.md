# FC 26 – Análise de Posições por Nacionalidade
## Visão Geral

Este projeto realiza uma análise exploratória dos dados de jogadores do **FC 26 (EA Sports FC)** para investigar uma hipótese frequentemente discutida no futebol: **alguns países produzem mais jogadores de determinadas posições do que outros**, o que poderia explicar carências históricas em seleções nacionais.

A motivação principal foi avaliar se problemas frequentemente apontados na Seleção Brasileira — especialmente em posições de meio-campo e laterais — estão relacionados a uma menor produção de jogadores nessas funções quando comparada a outras nações.

## Objetivos
- Identificar a distribuição de jogadores por posição entre diferentes nacionalidades.
- Verificar se estereótipos do futebol moderno possuem respaldo nos dados, como:
   - Brasileiros produzirem mais atacantes;
   - Italianos produzirem mais defensores;
   - Espanhóis produzirem mais meio-campistas.
- Comparar a quantidade de jogadores de cada setor atuando nas principais ligas do mundo.
- Avaliar se a falta de jogadores de destaque em determinadas posições está relacionada à quantidade de atletas produzidos pelo país.

## Base de Dados

Foi utilizada a base pública **FC 26 Player Data**, disponível no Kaggle, contendo informações de jogadores, clubes, posições, nacionalidades e atributos gerais.

Para aumentar a qualidade da análise:

- Foram considerados apenas atletas das ligas de primeira divisão (league_level = 1);
- As posições foram agrupadas em quatro grandes setores:
   - Atacante
   - Meia
   - Defensor
   - Goleiro
- Foram removidas posições de banco e reserva das comparações principais.

Metodologia
1. Carregamento e limpeza dos dados.
2. Seleção das variáveis mais relevantes para a análise.
3. Agrupamento das posições individuais em setores do campo.
4. Construção de tabelas cruzadas entre:
   - Nacionalidade × Setor
   - Nacionalidade × Posição específica
5. Criação de visualizações comparativas utilizando gráficos de barras empilhadas.]
   
## Principais Descobertas
### Quantidade de jogadores por nacionalidade

Entre os atletas atuando nas principais ligas do mundo, as nacionalidades com maior representação foram:

- Argentina
- Brasil
- Espanha
- França
- Suiça
- Noruega
- Dinamarca
- Holanda
- Alemanha
### Distribuição por setor

Os dados mostraram que praticamente todas as nacionalidades seguem uma distribuição semelhante:

**Meias > Defensores > Atacantes > Goleiros**

Isso contradiz a ideia de que determinados países concentram sua formação em apenas um setor específico do campo.

### Caso da Seleção Brasileira

Os resultados indicam que:

- O Brasil possui uma das maiores quantidades de meio-campistas entre todas as nacionalidades analisadas.
- Também apresenta números elevados de laterais direitos e esquerdos atuando nas principais ligas.
- Portanto, a percepção de escassez nessas posições não parece estar relacionada à quantidade de jogadores disponíveis.
- O Brasil possúi 16 pontas de 77 atacantes. Números um pouco mais altos que outras nacionalidades, como a Argentina e parecidos com a França e Noruega. Mas tem bem mais outras posições no total que pontas, o que nega a teoria de que o Brasil teria muito mais pontas que atacantes.

### Caso da Itália

A análise revelou um número surpreendentemente baixo de jogadores italianos nas principais ligas.

Após investigação, verificou-se que o dado reflete uma realidade observada no futebol italiano atual: grande presença de atletas estrangeiros em seus clubes, reduzindo o número de italianos atuando regularmente em alto nível.

### Gráficos Construídos

<img width="988" height="693" alt="image" src="https://github.com/user-attachments/assets/2337a04f-3755-4715-b629-b7ecadcbcefa" />
<img width="984" height="688" alt="image" src="https://github.com/user-attachments/assets/c2003a03-7241-465d-81a3-ffbe71892620" />
<img width="978" height="688" alt="image" src="https://github.com/user-attachments/assets/c8f32b8c-780a-41cc-a622-9c037d861d2d" />
<img width="990" height="693" alt="image" src="https://github.com/user-attachments/assets/2b93f4f2-3cd1-4fa9-9bf8-9f48ae755fec" />

### Conclusões

Os resultados sugerem que a hipótese inicial não se sustenta:

- Países tradicionalmente fortes em determinadas posições não apresentam diferenças significativas na distribuição de jogadores por setor.
- O Brasil não produz proporcionalmente menos meio-campistas ou laterais do que outras grandes seleções.
- Problemas de desempenho ou escassez percebida em determinadas posições parecem estar mais relacionados à **qualidade dos jogadores formados do que à quantidade produzida.**

## Limitações
- A base do FC 26 não contempla todos os campeonatos do mundo.
- Algumas ligas asiáticas e africanas possuem representação limitada ou inexistente devido a licenciamento.
- A análise considera principalmente jogadores presentes nas grandes ligas internacionais.
 
## Próximos Passos
- Integrar dados do Transfermarkt via web scraping.
- Incluir reservas e elencos completos das equipes.
- Incorporar métricas de desempenho individuais.
- Avaliar não apenas a quantidade, mas também a qualidade dos jogadores produzidos por cada país.
- Expandir a análise para campeonatos não licenciados no FC 26.

## Tecnologias Utilizadas
- Python
- Pandas
- Matplotlib
- KaggleHub
- Google Colab / Jupyter Notebook
 
## Fonte dos Dados

Dataset: FC 26 Player Data (Kaggle) : https://www.kaggle.com/datasets/rovnez/fc-26-fifa-26-player-data

**Autor:** Guilherme Vogt
**Projeto: ** Análise de posições por nacionalidade utilizando dados do FC 26.

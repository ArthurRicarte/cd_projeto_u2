# cd_projeto_u2
Repositório para os trabalhos dos Projetos U2 e U3 da matéria de Ciência de Dados no BTI - IMD - UFRN

Tema: Segurança na escola, com os microdados do SAEB 2023 (INEP) e, para validar, a PeNSE 2024 (IBGE).

**Pergunta:** os alunos se sentem seguros na escola? O que está ligado a isso?

## U3: segmentação das escolas (agrupamento)
**Pergunta:** em quais escolas os alunos se sentem seguros, e o que essas escolas têm de diferente das outras?

**Objetivo:** colocar as escolas num ranking de sensação de segurança, do grupo **A** (alunos mais seguros) ao **E** (menos seguros), descrever o perfil de cada grupo e descobrir quais fatores mais separam as escolas seguras das inseguras. Usa todos os dados da U2: alunos (5º ano, 9º ano e 3ª série EM), diretores, professores, escolas e PeNSE 2024 (por estado).

Ordem: `coleta.ipynb` → `preparacao_agrupamento.ipynb` → `agrupamento.ipynb`.

- `preparacao_agrupamento.ipynb`: explica a escolha dos dados (com a lista do que entrou e do que ficou de fora), monta a tabela com uma escola por linha (`dados_agrupamento/escolas.csv`), separa as séries, mostra o que anda junto com a insegurança e o achado principal (escola violenta com bom clima tem menos alunos inseguros do que escola tranquila com clima ruim), e prepara as variáveis para o agrupamento. Figuras e tabelas em `resultados_agrupamento/`.
- `agrupamento.ipynb`: escolhe o número de grupos (cotovelo e silhueta), forma 5 grupos com K-Means, ordena de A (menos inseguros) a E (mais inseguros), descreve o perfil de cada grupo, cruza com o que ficou fora do modelo e testa a estabilidade.

**Resultado principal:** o grupo B tem 2 a 3 vezes mais violência que o D, mas menos alunos inseguros (21% × 24%), porque o clima em sala é melhor. A violência pesa, mas o clima com os professores pesa mais. Muros, polícia e projetos não separam os grupos.

## Como rodar
```bash
pip install -r requirements.txt
jupyter notebook coleta.ipynb
```
Também dá para abrir o `coleta.ipynb` no Google Colab.

Na primeira vez, o notebook baixa os microdados do SAEB 2023 do site do INEP (~700 MB) e coloca as tabelas .csv na pasta `tabelas_csv/`. Depois disso, ele só lê as tabelas que já estão lá.

Depois de rodar o `coleta.ipynb`, rode o `seguranca_escola.ipynb` para gerar as figuras e tabelas da análise. Ele também baixa as tabelas de segurança da PeNSE 2024 do IBGE (~1 MB) para `dados_externos/`.

Link dos dados: https://download.inep.gov.br/microdados/microdados_saeb_2023.zip

## Arquivos
- `coleta.ipynb`: baixa os dados e dá uma primeira olhada nas tabelas que usamos (alunos do 9º ano, diretores e professores): respostas em branco, a pergunta de segurança e quantas escolas dá para ligar entre as tabelas
- `seguranca_escola.ipynb`: os alunos se sentem seguros na escola? Descreve a resposta dos alunos em relação às demais variáveis, cruza com a violência relatada por diretores e professores (SAEB 2023) e valida com a PeNSE 2024 (IBGE). Rodar depois do `coleta.ipynb`.
- `seguranca_escola.md`: resultados dessa análise (figuras e tabelas em `resultados_seguranca/`)
- `dicionario_de_dados.md`: tabelas e variáveis usadas
- `primeiras_analises.md`: viabilidade, qualidade e primeiras conclusões
- `dicionario_saeb/`: dicionário oficial do INEP
- `documentos_microdados_saeb/`, `escalas_de_proficiencia/`, `matrizes_de_referencia/`: documentos oficiais do INEP que vêm junto com os dados

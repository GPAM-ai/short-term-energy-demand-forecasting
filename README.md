# TCC 2 — Previsão de carga elétrica nos submercados brasileiros

Este repositório reúne o código e os dados utilizados no Trabalho de Conclusão de Curso sobre **previsão de carga elétrica agregada três horas à frente** nos submercados brasileiros. A pesquisa compara seis modelos — **SARIMAX, Prophet, Random Forest, XGBoost, LSTM-CNN e PatchTST** — e quatro métodos de referência (previsão ingênua, sazonal diária, sazonal semanal e média móvel de três horas).

O experimento utiliza registros semi-horários de carga verificada do **Operador Nacional do Sistema Elétrico (ONS)**, referentes aos submercados **Norte (`N`), Nordeste (`NE`), Sul (`S`) e Sudeste/Centro-Oeste (`SECO`)**. Os dados necessários para reconstruir a série tratada estão disponibilizados neste repositório, na pasta [`data/`](data/).

## Estrutura dos dados disponíveis

O diretório `data/` contém **exatamente dois arquivos**:

```text
data/
├── ons_bruto_2024_2025.parquet
└── ons_2024_2025_TRATADO.parquet
```

| Arquivo | Registros | Colunas | Conteúdo |
| --- | ---: | ---: | --- |
| [`ons_bruto_2024_2025.parquet`](data/ons_bruto_2024_2025.parquet) | 140.352 | 12 | Coleta original da API do ONS, com campos temporais, identificação da área de carga e medições/componentes da carga. |
| [`ons_2024_2025_TRATADO.parquet`](data/ons_2024_2025_TRATADO.parquet) | 140.352 | 3 | Série organizada para análise, com região, data/hora UTC e carga global corrigida. |

Essas quantidades e os nomes das colunas foram conferidos nos arquivos Parquet disponibilizados com este projeto. A base tratada **não contém** colunas de defasagens, médias móveis, calendário, `target_3h` ou divisão em treinamento/validação/teste: essas estruturas são produzidas posteriormente pelo notebook de experimentos.

### Fonte, período e granularidade

- **Fonte:** [ONS — Carga de Energia Verificada](https://dados.ons.org.br/dataset/carga-energia-verificada), por meio da API de carga verificada.
- **Anos de referência:** 2024 e 2025.
- **Granularidade:** observações a cada **30 minutos**, por submercado.
- **Quantidade:** 140.352 observações no total, correspondentes a **35.088 por submercado**.
- **Cobertura temporal em UTC:** de **2024-01-01 03:30:00** a **2026-01-01 03:00:00**, conforme os instantes armazenados. O último timestamp em UTC pertence a 1º de janeiro de 2026 porque a seleção considera os dias de referência locais de 2024 e 2025.
- **Variável de interesse:** carga global verificada, em **MWmed** (potência média no intervalo, e não energia elétrica acumulada).
- **Referência temporal:** o horário de medição corresponde ao **encerramento** de cada intervalo semi-horário. O UTC é preservado na série; o fuso `America/Sao_Paulo` é utilizado para derivar atributos de calendário.

### Colunas do arquivo bruto

O arquivo [`ons_bruto_2024_2025.parquet`](data/ons_bruto_2024_2025.parquet) preserva os seguintes **12 campos**:

| Coluna | Descrição / papel no projeto |
| --- | --- |
| `cod_areacarga` | Identificador da área de carga fornecido pelo ONS. |
| `din_atualizacao` | Instante de atualização do registro na origem. |
| `dat_referencia` | Data de referência informada pelo ONS. |
| `din_referenciautc` | Data e hora do encerramento do intervalo de medição, em UTC. |
| `val_cargaglobal` | **Carga global verificada** utilizada como variável de interesse, em MWmed. |
| `val_cargaglobalcons` | Campo de carga global com consistência, conforme nomenclatura do ONS. |
| `val_cargaglobalsmmgd` | Componente de carga global identificada pelo ONS como sem MMGD. |
| `val_cargasupervisionada` | Componente de carga supervisionada. |
| `val_carganaosupervisionada` | Componente de carga não supervisionada. |
| `val_cargammgd` | Componente relacionada à micro e minigeração distribuída (MMGD). |
| `val_consistencia` | Valor de consistência informado na origem. |
| `area_consulta` | Identificador da área utilizada na consulta dos dados. |

O estudo utiliza **`val_cargaglobal`** como série-alvo. Os demais campos são mantidos no arquivo bruto para rastreabilidade; suas definições oficiais devem ser consultadas no [dicionário de dados do ONS](https://dados.ons.org.br/dataset/carga-energia-verificada).

### Colunas do arquivo tratado

O arquivo [`ons_2024_2025_TRATADO.parquet`](data/ons_2024_2025_TRATADO.parquet) possui **somente três colunas**:

| Coluna | Tipo armazenado | Descrição |
| --- | --- | --- |
| `regiao` | Texto | Submercado (`N`, `NE`, `S` ou `SECO`). |
| `data_hora_utc` | Data/hora com fuso UTC | Instante de encerramento do intervalo de 30 minutos. |
| `carga` | Número decimal (`float64`) | Carga global tratada, em MWmed. |

Esse arquivo é o **ponto de partida recomendado** para reconstruir os experimentos, porque conserva a série temporal em formato simples e já incorpora a correção de uma medição inválida.

## Pré-processamento e correção dos dados

O fluxo documentado no notebook consiste nas seguintes etapas:

1. **Seleção e organização:** seleção dos quatro submercados, ordenação por região e instante UTC e conferência da frequência semi-horária.
2. **Regularização temporal:** construção/verificação da sequência de intervalos de 30 minutos, com controle de duplicidades e ausências.
3. **Correção pontual:** foi identificada uma carga global negativa no **Norte**, em **2024-02-08 às 13:30 UTC**, com valor original de **−187,60767 MWmed**. A medição foi substituída por **7.332,8013 MWmed**, obtidos por interpolação linear entre os registros adjacentes (**7.884,9736 MWmed** às 13:00 e **6.780,6290 MWmed** às 14:00). A observação original permanece no arquivo bruto.
4. **Padronização para modelagem:** construção da série com as colunas `regiao`, `data_hora_utc` e `carga`, preservando os instantes UTC.

A interpolação descrita acima é **um tratamento realizado neste trabalho**, não uma alteração efetuada pelo ONS. O portal original realiza atualizações e revisões de consistência dos dados; por isso, coletas posteriores podem apresentar diferenças em relação ao arquivo bruto aqui preservado.

## Transformação para o problema de previsão

A tarefa é prever **um único valor de carga três horas à frente**. Como a frequência é semi-horária, o horizonte corresponde a **seis passos de 30 minutos**:

$$
\hat{y}_{t+6} = f(\text{informações disponíveis até } t).
$$

Para cada região, o notebook cria a variável-alvo por deslocamento temporal:

```python
dados = dados.sort_values(["regiao", "data_hora_utc"]).copy()
dados["target_time"] = dados["data_hora_utc"] + pd.Timedelta(hours=3)
dados["target_3h"] = dados.groupby("regiao")["carga"].shift(-6)
```

Além do alvo, a engenharia de atributos empregada nos modelos tabulares inclui:

- **Defasagens:** 1, 2, 6, 12, 48, 96 e 336 intervalos da carga observada.
- **Referências sazonais alinhadas ao instante previsto:** 42 e 330 intervalos anteriores à origem, referentes à mesma meia hora do dia anterior e da semana anterior ao alvo.
- **Médias móveis:** janelas de 6, 12 e 48 observações históricas, considerando apenas valores disponíveis na origem.
- **Calendário do instante previsto:** representações cíclicas da hora e do dia da semana, mês e indicador de fim de semana.
- **LSTM-CNN:** janelas de 48 passos em três canais (carga recente, carga de uma semana antes e calendário).
- **PatchTST:** janela histórica univariada de 384 observações.

As **janelas deslizantes avançam 30 minutos a cada previsão**. As redes neurais e os modelos tabulares não recebem necessariamente o mesmo formato de entrada, mas são avaliados sobre os mesmos instantes e o mesmo horizonte.

Após gerar as defasagens e o alvo e descartar instantes sem histórico/alvo completo, a base supervisionada possui **138.984 amostras** (**34.746 por submercado**). Essa quantidade é **derivada durante o processamento** e não corresponde ao número de linhas do arquivo tratado publicado em `data/`.

### Partições temporais da modelagem

As amostras foram divididas cronologicamente pela **data do alvo**, sem embaralhamento aleatório:

| Partição | Amostras (quatro submercados) | Proporção aproximada |
| --- | ---: | ---: |
| Treinamento (antes do ajuste de segurança temporal) | 83.388 | 60% |
| Validação | 27.796 | 20% |
| Teste | 27.800 | 20% |
| **Total** | **138.984** | **100%** |

Para impedir vazamento temporal na passagem do treinamento à validação, foram excluídos os exemplos de treinamento cujos alvos ainda não estariam disponíveis na primeira origem de previsão da partição seguinte, restando **83.368** exemplos utilizáveis nessa etapa. Na avaliação final, o histórico de treinamento e validação foi utilizado conforme o protocolo temporal de cada modelo, sem usar os valores futuros do teste para ajustar seus parâmetros.

## Como abrir os arquivos

O formato [Apache Parquet](https://parquet.apache.org/) preserva os tipos das colunas e é adequado ao armazenamento de séries temporais tabulares. Para leitura em Python:

```bash
pip install pandas pyarrow
```

```python
from pathlib import Path
import pandas as pd

pasta = Path("data")

bruto = pd.read_parquet(pasta / "ons_bruto_2024_2025.parquet")
tratado = pd.read_parquet(pasta / "ons_2024_2025_TRATADO.parquet")

print("Arquivo bruto:", bruto.shape)
print("Colunas:", bruto.columns.tolist())

print("Arquivo tratado:", tratado.shape)
print("Colunas:", tratado.columns.tolist())

print(tratado.groupby("regiao").size())
print(tratado.head())
```

Para examinar a correção pontual documentada:

```python
instante = pd.Timestamp("2024-02-08 13:30:00", tz="UTC")

original = bruto.loc[
    (bruto["cod_areacarga"] == "N")
    & (pd.to_datetime(bruto["din_referenciautc"], utc=True) == instante),
    ["cod_areacarga", "din_referenciautc", "val_cargaglobal"],
]

corrigido = tratado.loc[
    (tratado["regiao"] == "N")
    & (tratado["data_hora_utc"] == instante),
    ["regiao", "data_hora_utc", "carga"],
]

print("Registro bruto:\n", original)
print("Registro tratado:\n", corrigido)
```

Os exemplos acima devem ser executados a partir da **raiz do repositório**.

## Código e resultados

O notebook do TCC documenta a geração de atributos, o treinamento e a avaliação de **SARIMAX, Prophet, Random Forest, XGBoost, LSTM-CNN e PatchTST**, além das referências ingênua, sazonal diária, sazonal semanal e média móvel de três horas. As comparações utilizam as métricas **MAE, RMSE, MAPE e $R^2$**.

**Importante:** os dois Parquets de `data/` são as bases da pesquisa. Os arquivos de previsões e de métricas, quando exportados pelo notebook, são **resultados experimentais derivados**, não colunas adicionais desses dois datasets.

## Licença, origem e atribuição

O conjunto [Carga de Energia Verificada](https://dados.ons.org.br/dataset/carga-energia-verificada) é publicado pelo ONS sob **Creative Commons Atribuição (CC BY)**. A licença permite a reutilização e a adaptação dos dados mediante o devido crédito à fonte e a indicação das alterações realizadas. Neste projeto, as alterações incluem o recorte temporal e regional, a padronização da série e a correção pontual descrita acima.

**Referência da fonte:** Operador Nacional do Sistema Elétrico (ONS). *Carga de Energia Verificada*. Portal de Dados Abertos do ONS. Disponível em: https://dados.ons.org.br/dataset/carga-energia-verificada.

A licença dos dados de origem **não define automaticamente a licença do código-fonte** deste repositório. Para licenciar o código, é necessário disponibilizar um arquivo `LICENSE` específico.

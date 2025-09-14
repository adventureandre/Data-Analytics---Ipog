# Data Analytics — Ipog

Este repositório reúne notebooks, dados e artefatos visuais usados em estudos e experimentos de análise de dados. Ele inclui um arquivo de dados (`titanic.txt`), notebooks Jupyter com análises exploratórias, imagens de gráficos já geradas e uma página HTML simples para visualização local.

## Estrutura do repositório

- `possivel-problema.ipynb` — Notebook com um estudo/experimento específico (possível depuração ou análise de um problema).
- `Untitled.ipynb`, `Untitled2.ipynb` — Notebooks auxiliares/rascunhos para testes rápidos.
- `titanic.txt` — Arquivo de dados usado em exercícios/experimentos (formato simples de texto; ver instruções de leitura no notebook correspondente).
- `barras_notas.png`, `histograma_notas.png` — Imagens de gráficos de barras e histograma, geradas a partir de dados analisados nos notebooks.
- `index.html` — Página HTML simples que pode ser aberta no navegador para visualizar conteúdo estático relacionado aos resultados.

## Pré-requisitos

Você pode usar este repositório de duas formas:

1) Localmente, com Jupyter Notebook/Lab ou VS Code:
- Python 3.9+ (recomendado 3.10 ou superior)
- Jupyter Notebook ou JupyterLab
- (Opcional) VS Code com a extensão “Jupyter”

2) No Google Colab (sem instalação local):
- Conta Google e acesso ao Google Colab

## Como usar

### Executar notebooks localmente

- Abra o VS Code ou o JupyterLab.
- Carregue o notebook desejado (`possivel-problema.ipynb`, `Untitled.ipynb` ou `Untitled2.ipynb`).
- Se necessário, instale bibliotecas mencionadas no topo do notebook (por exemplo: pandas, numpy, matplotlib, seaborn). As dependências exatas variam conforme o notebook; veja as células iniciais.
- Execute as células em sequência (Kernel > Restart & Run All) para reproduzir os resultados e gerar artefatos (imagens) quando aplicável.

Dica: Se o `titanic.txt` estiver em um formato separado por vírgulas ou ponto e vírgula, você pode ler assim nos notebooks (exemplo com pandas):

```python
import pandas as pd

# Ajuste o separador conforme necessário: sep="," ou sep=";" ou sep="\t"
df = pd.read_csv("titanic.txt", sep=",", encoding="utf-8", engine="python")
df.head()
```

### Executar no Google Colab

- Acesse o Google Colab e crie um novo notebook, ou faça upload de um dos arquivos `.ipynb` deste repositório.
- Faça upload também do arquivo `titanic.txt` para o ambiente do Colab (menu Arquivo > Fazer upload), ou monte o Google Drive.
- Ajuste caminhos de arquivo conforme necessário (por exemplo, use `"/content/titanic.txt"`).
- Execute as células normalmente.

## Visualizações e imagens

As imagens `barras_notas.png` e `histograma_notas.png` são resultados de análises presentes nos notebooks. Você pode:

- Regerar as imagens executando as células de plot correspondentes.
- Abrir as imagens diretamente para inspeção rápida.

Se estiver usando matplotlib, exemplo básico para salvar figuras:

```python
import matplotlib.pyplot as plt

# ... código de plot ...
plt.savefig("barras_notas.png", dpi=150, bbox_inches="tight")
```

## Página HTML (`index.html`)

- Abra `index.html` diretamente no navegador para visualizar o conteúdo.
- (Opcional) Se usar o VS Code, você pode usar uma extensão de “Live Server” para recarregar a página automaticamente ao modificar arquivos.

## Boas práticas e organização sugerida

- Dê nomes descritivos aos notebooks quando estabilizarem (ex.: `analise-titanic.ipynb`).
- Centralize funções utilitárias em um arquivo Python (ex.: `utils.py`) se estiver reutilizando código.
- Considere adicionar um `requirements.txt` com as dependências usadas (pandas, numpy, matplotlib, seaborn, etc.).

Exemplo de `requirements.txt` sugerido:

```
pandas
numpy
matplotlib
seaborn
```

## Próximos passos (opcional)

- Documentar o formato de `titanic.txt` (delimitador, encoding, dicionário de variáveis).
- Consolidar notebooks em um fluxo único (exploração, limpeza, modelagem, visualização).
- Adicionar testes rápidos para funções utilitárias, se criadas.
- Publicar visualizações em uma página HTML mais detalhada ou em um dashboard simples.

## Licença

Nenhuma licença foi especificada neste repositório. Se desejar compartilhar ou reutilizar este conteúdo, considere adicionar uma licença (por exemplo, MIT, Apache-2.0) conforme sua necessidade.

## Contato

Se tiver dúvidas, sugestões ou encontrar problemas, abra uma issue ou entre em contato com o mantenedor do repositório.

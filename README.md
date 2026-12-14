# Evasão no ensino superior

MVP de Análise de Dados e Boas Práticas · Paulo Henrique Pereira da Silva

[Abrir no Google Colab](https://colab.research.google.com/github/phpaulohenriquee/mvp-evasao-academica/blob/main/mvp.ipynb) · [Ler o notebook com os resultados](mvp.ipynb) · [Acessar os dados](dados/data.csv)

O projeto investiga a evasão entre 4.424 estudantes do Instituto Politécnico de Portalegre, em Portugal. Cada linha descreve um estudante que ingressou entre os anos letivos de 2008/2009 e 2018/2019. A situação acadêmica foi registrada ao fim da duração prevista do curso. Quem ainda estava matriculado pode ter concluído ou abandonado o curso depois desse período.

## Perguntas

| Pergunta | Onde consultar |
| --- | --- |
| H1 · Como a evasão varia conforme a bolsa de estudos, a existência de dívidas e o pagamento das taxas acadêmicas? | Seções 4.3.1 e 4.3.4 |
| H2 · Como o desempenho no primeiro semestre se relaciona com a situação acadêmica observada? | Seção 4.3.2 |
| H3 · Como a proporção de evasão varia entre cursos e turnos? | Seções 4.3.3 e 4.3.4 |
| H4 · Como os estudantes se distribuem entre evasão, matrícula ativa e conclusão? | Seção 4.2.1 |

A seção 5 documenta a conversão dos códigos em categorias, compara cenários com e sem idades extremas e explica o cálculo da aprovação para estudantes com disciplinas inscritas. A seção 6 reúne as respostas e os limites da análise.

## Como reproduzir

1. Abra [mvp.ipynb no Colab](https://colab.research.google.com/github/phpaulohenriquee/mvp-evasao-academica/blob/main/mvp.ipynb) e conecte um ambiente Python.
2. Em **Ambiente de execução**, selecione **Executar tudo**. O notebook lê o [CSV diretamente do GitHub](https://raw.githubusercontent.com/phpaulohenriquee/mvp-evasao-academica/main/dados/data.csv) e consulta o [dicionário da UCI](https://archive.ics.uci.edu/api/dataset?id=697). A execução requer acesso à internet. Os dados são públicos e dispensam upload manual ou credenciais do autor.
3. Confirme que a leitura inicial retorna 4.424 linhas e 37 colunas e consulte as verificações da Tabela 21, na seção 5.5.

Para executar em Jupyter, abra o mesmo notebook em um ambiente com as bibliotecas abaixo. A seção 3 imprime as versões em uso.

| Ambiente testado | Versão |
| --- | --- |
| Python | 3.12.10 |
| pandas | 2.3.3 |
| NumPy | 2.3.5 |
| Matplotlib | 3.10.0 |
| Seaborn | 0.13.2 |
| SciPy | 1.16.3 |

## Dados e atribuição

O arquivo [dados/data.csv](dados/data.csv) é uma cópia sem alterações do CSV obtido em 20/11/2026. O separador de colunas é ponto e vírgula. As transformações ocorrem em memória e preservam a base de origem.

- Realinho, V., Vieira Martins, M., Machado, J. e Baptista, L. (2021). [Predict Students’ Dropout and Academic Success](https://doi.org/10.24432/C5MC89). UCI Machine Learning Repository. Dados distribuídos sob a licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Realinho, V., Machado, J., Baptista, L. e Martins, M. V. (2022). [Predicting Student Dropout and Academic Success](https://doi.org/10.3390/data7110146). *Data*, 7(11), 146.

As referências e a declaração de uso de inteligência artificial constam na seção 7 do notebook.

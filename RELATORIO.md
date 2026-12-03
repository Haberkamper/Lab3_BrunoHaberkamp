# Relatório

> [!CAUTION]
>
> - Você <ins>**não**</ins> **pode utilizar ferramentas de IA para escrever este relatório**.

## Identificação

- **Nome**: `Bruno Machado Haberkamp`
- **Cartão UFRGS:** `00314594`

## Dados utilizados

> [!IMPORTANT]
>
> - Os dados utilizados devem ser informados como **links** para as fontes originais.
> - Se houver mais de um conjunto de dados, liste todos separadamente.
> - Para cada conjunto de dados, inclua também uma **descrição curta** explicando os dados.

1. **Dataset 1**: [Acidentes de Trânsito em Porto Alegre — Dados Abertos POA](https://dadosabertos.poa.br/dataset/acidentes-de-transito-acidentes)
    * **Descrição curta**: `Registro de acidentes no município de Porto Alegre, tipificados de acordo com existência ou não de pessoas feridas e vítimas fatais decorrentes do acidente de trânsito.`


## Código-fonte da visualização

> [!IMPORTANT]
>
> - Indique abaixo onde está, dentro deste repositório, o código-fonte usado para gerar a visualização.

- **Arquivo principal**: [vis_acidentes_poa.ipynb](vis_acidentes_poa.ipynb)
- **Arquivos complementares (se houver)**: `Nenhum`

## Imagem da visualização gerada

> [!IMPORTANT]
>
> - Insira aqui uma imagem da visualização criada por você. Troque `imagem-da-visualizacao.png` pelo caminho correto do arquivo no repositório. 
> - Se você criou alguma visualização interativa, então descreva aqui como acessá-la. Por exemplo, se for uma página HTML, coloque o link, ou se for uma visualização 3D, descreva como compilar e executar o código. 


![Visualização resultante](vis-acidentes-poa.png)

## Descrição da visualização

### Legenda (*caption*)

> [!IMPORTANT]
>
> - Escreva um texto curto explicando como interpretar a visualização. Descreva os elementos visuais, eixos, cores, símbolos ou interações relevantes.
> - Este texto seria a legenda (*caption*) que acompanharia a figura em uma publicação, por exemplo.

`A visualização traz dois mapas de calor alinhados verticalmente, construídos com os registros de acidentes em POA. Cada célula cruza o dia da semana (eixo vertical) com a hora do dia (eixo horizontal), compartilhado entre os dois painéis para a comparação. O painel A utiliza a escala azul para o número absoluto de acidentes, ao passo que o painel B utiliza a escala do amarelo ao vermelho para indicar a proporção dos acidentes graves ou fatais.`

### Conclusão demonstrada pela visualização

> [!IMPORTANT]
>
> - Escreva uma conclusão curta sobre os dados com base na visualização.
> - Explique qual insight, padrão ou tendência pode ser observado.

`Com base na visualização apresentada, podemos observar uma inversão entre frequência e gravidade, ou seja, os horários em que mais acontecem os acidentes em Porto Alegre não são os mesmos em que eles têm mais chances de serem graves ou fatais. 77,2% dos acidentes ocorrem entre 07h e 18h, com ênfase em dias úteis. Enquanto a taxa de acidentes graves ou fatais fica em 4,6% no período diurno, ela sobe para 20,8% entre 21h e 23h (4,5× maior), com os maiores percentuais concentrados às 21h e 22h em quase todos os dias da semana, e segue acima da média diurna durante a madrugada. Tendo isso em vista, pode-se concluir que o salto noturno da gravidade dos acidentes pode refletir tanto fatores de risco mais severos quanto uma possível subnotificação de acidentes de menor gravidade neste período.`

# Análise de Desempenho e Satisfação — Restaurante Sabor do Cerrado

## Objetivo do Projeto
Este projeto analisa os resultados comerciais e operacionais do restaurante **Sabor do Cerrado**, com foco em identificar os motivos da queda na avaliação média dos clientes ao longo do período analisado.

## Principais Indicadores (KPIs)
- **Faturamento Total:** R$ 364.872,80
- **Total de Pedidos:** 4.474
- **Ticket Médio:** R$ 81,55
- **Média de Avaliação:** 4,43
- **Tempo Médio de Entrega:** 40,68 min

## Principal Descoberta
Ao cruzar os dados de satisfação com as métricas operacionais, ficou claro que **o aumento no tempo de entrega dos pedidos foi o maior responsável pela queda nas avaliações**. Os dados mostram uma relação direta entre os atrasos nas entregas e a redução da nota dada pelos clientes.

## Visualização do Dashboard

### Página 1 — Visão Geral de Faturamento
Faturamento por mês, categoria de produto, canal de pedido e bairro.
![Página 1 - Faturamento](Dashboard_Pagina_1.png)

### Página 2 — Avaliações e Canais de Pedido
Evolução da média de avaliação ao longo dos meses, por canal de pedido e por bairro.
![Página 2 - Avaliações](Dashboard_Pagina_2.png)

### Página 3 — Impacto do Tempo de Entrega
Relação entre o tempo de entrega, volume de pedidos por categoria e queda na avaliação dos clientes.
![Página 3 - Tempo de Entrega](Dashboard_Pagina_3.png)

## Arquivos do Repositório
- `Sabor_Cerrado_Analise.pbix` — Arquivo do projeto no Power BI Desktop.
- `Relatório Sabor do Cerrado.pdf` — Versão em PDF para visualização rápida.

## Como abrir o projeto localmente
1. Certifique-se de ter o **Power BI Desktop** instalado no seu computador (disponível gratuitamente na Microsoft Store ou no site oficial da Microsoft).
2. Clique no arquivo `Sabor_Cerrado_Analise.pbix` na lista de arquivos deste repositório.
3. Clique no botão **Download raw file** (ícone de seta para baixo) no canto superior direito para baixar o arquivo.
4. Após o download, clique duas vezes em `Sabor_Cerrado_Analise.pbix` para abri-lo diretamente no Power BI Desktop e explorar os gráficos e filtros interativamente.

## Ferramentas Utilizadas
- **Power BI Desktop** (Modelagem de dados, medidas em DAX e visualização)
- **Power Query** (Limpeza e tratamento dos dados)

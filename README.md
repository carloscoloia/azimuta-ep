# Azimuta EP

Ferramenta de campo para engenharia de rede móvel, criada por Carlos Douglas Coloia de Carvalho.

O Azimuta EP importa planilhas EP e desenha no mapa os setores 2G, 3G, 4G e 5G de cada site pelo azimute, para conferir em campo para onde cada antena realmente aponta.

## O que faz

- Importa EP em .xlsx, .xlsm, .csv ou .txt, reconhecendo as colunas automaticamente
- Desenha as pétalas dos setores 2G/3G/4G/5G no mapa pelo azimute, cada tecnologia com sua cor
- Filtros por tecnologia, banda, frequência (MHz), PCI/PSC/BSIC, TAC/LAC, cidade e site
- Frequência lida da coluna da EP ou convertida do canal (ARFCN, UARFCN, EARFCN, NARFCN)
- Bússola ao vivo com declinação magnética editável, comparando o rumo do aparelho com o azimute do setor
- Base salva no aparelho, sem precisar reimportar a EP a cada abertura
- Relatório de campo com foto, azimute medido, observação, data, hora e GPS, exportável em CSV e HTML

## Versões

- **v1.4** — filtro por frequência e suporte a sites 2G e 3G
- **v1.3** — correção de instalação no Android
- **v1.2** — bússola, base salva, declinação e relatório de campo

## Como usar

Abra o `ep_app.html` no navegador ou instale o APK Android. Carregue a planilha EP, toque num setor para ver os detalhes e use a bússola para conferir o alinhamento em campo.

## Autor

Carlos Douglas Coloia de Carvalho — telecomunicações, engenharia de rede móvel.

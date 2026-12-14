# Python Neural Brain 3D

Protótipo interativo de um grafo de conhecimento em formato cerebral, baseado na documentação oficial do Python 3.16.

## Como abrir no Ubuntu

1. Extraia o ZIP.
2. Entre na pasta.
3. Dê dois cliques em `python_brain_3d.html`.

Ou pelo terminal:

```bash
cd ~/Downloads/python_brain_3d
xdg-open python_brain_3d.html
```

O navegador precisa de internet na primeira abertura, pois a visualização 3D carrega Three.js e 3d-force-graph via CDN.

## Controles

- Arrastar: gira o cérebro
- Scroll: aproxima/afasta
- Clique em um nó: abre explicação e aproxima a câmera;
- Busca: digite um conceito e pressione Enter
- Foco: mostra apenas o conceito selecionado e seus vizinhos
- Malha neural: liga/desliga os pontos decorativos que formam a silhueta cerebral

## Estrutura

- `python_brain_3d.html`: aplicativo completo
- `python_graph_data.json`: nós e relações do mapa didático

## Observação

O mapa é uma condensação didática da documentação, não uma cópia de cada título ou parágrafo.
Isso evita um grafo ilegível e permite adicionar mais camadas depois.

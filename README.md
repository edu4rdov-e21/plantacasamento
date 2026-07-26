# Planta interativa do casamento

Simulador de layout do terreno. Arquivo único e autossuficiente: `index.html`.
Abre com dois cliques, funciona offline, não precisa de servidor.

## O que é

Planta baixa em escala real (metros) montada a partir das 4 fotos do local.
Tudo que está na planta é móvel: cadeiras, mesas, palmeiras, casa, muro,
estacionamento, estrada, tenda.

## Base do desenho

O layout inicial reproduz o que aparece nas fotos:

- mata fechada no fundo, com os montes de terra na linha das árvores
- 8 palmeiras imperiais, incluindo o grupo do centro
- casa em obra à direita, com varanda, muro cinza e a construção do vizinho atrás
- estrada de terra cortando a frente do lote e subindo até a casa
- poço/tampa no gramado e o carro estacionado

Em cima disso entrou o programa do evento: cerimônia entre as palmeiras,
festa do lado esquerdo, estacionamento no fundo.

**As medidas do lote (90 × 68 m) são chute a partir das fotos.** Quando tiver a
medida real, muda nos dois campos do painel direito que a planta inteira se ajusta.

## Como usar

| Ação | Como |
|---|---|
| Mover | arrasta |
| Selecionar | clica; `⇧` + clique adiciona à seleção |
| Girar | alça redonda acima do item, ou `[` e `]` |
| Redimensionar | alças dos cantos e das bordas |
| Duplicar | `⌘D`, ou `⌥` + arrastar |
| Adicionar | clica num item da paleta da esquerda |
| Excluir | `Delete` |
| Desfazer | `⌘Z` |
| Navegar | arrasta o fundo vazio |
| Zoom | scroll; `0` enquadra tudo |
| Medir distância | botão **Medir**, depois dois cliques |
| Ver sombra do sol | botão **Sombra** + os dois sliders da direita |

O bloco de cadeiras não é um desenho fixo: mudando fileiras, colunas e corredor,
a contagem de lugares no rodapé acompanha. Mesmo esquema no estacionamento, que
recalcula as vagas conforme o tamanho da área e da vaga.

## Salvar

Salva sozinho no navegador (localStorage). O botão **Salvar** baixa um `.json`
para guardar uma versão ou mandar para alguém, e **Abrir** carrega de volta.
**PNG** exporta a planta como imagem, boa para mandar no WhatsApp do buffet.

**Recomeçar** apaga tudo e volta ao layout inicial.

## Rodar num servidor local

```bash
python3 -m http.server 4201 --directory apps/planta-casamento
```

Também está em `.claude/launch.json` com o nome `planta-casamento`.

## Arquivos

- `index.html` — o simulador inteiro, com as fotos embutidas em base64
- `fotos/` — as 4 fotos originais comprimidas (fonte do base64)

# Modelos personalizados com IA externa

[English](Custom-Models) | **Português**

Você não precisa do OpenRouter (nem de nenhuma chave de API no plugin) para criar suas próprias estruturas. É possível gerar o JSON **com qualquer chat de IA** (Claude, ChatGPT, etc.), salvo na pasta `prebuilts/` e o NPC construtor cria no jogo. Esta página explica todo o fluxo, com o prompt oficial, um exemplo completo e o preview 3D.

## 1. Gerar o JSON com uma IA externa

O plugin já inclui dois arquivos dentro de `plugins/AIBuilder/prebuilts/` (copiados na primeira execução):

- **`PROMPT-EN.md`** — um prompt pronto que força a IA a responder apenas com JSON compatível com o AIBuilder.
- **`exemplo_abrigo.json.example`** — um exemplo completo e válido (um abrigo de madeira).

**Fluxo:**

1. Abra seu chat de IA favorito.
2. Copie tudo entre `=== BEGIN PROMPT ===` e `=== END PROMPT ===` do `PROMPT-EN.md` (também no repositório: [PROMPT-EN.md](https://github.com/ElitonVita/aibuilder-plugin/blob/main/src/prebuilt-kit/PROMPT-EN.md)).
3. Cole e adicione seu pedido no final (onde está `## REQUEST`).
4. A IA deve responder com **um único arquivo JSON bruto, sem mais nada** (sem markdown, sem comentários).

O prompt aplica as regras que o importador verifica: `id` minúsculo e único, coordenadas relativas ao canto da área, `y >= -1`, apenas blocos sólidos, temas seguros para crianças, sem coordenadas do mundo, sem materiais proibidos (TNT, lava, blocos de comando, etc.).

## 2. Salvar na pasta `prebuilts/`

Salve a resposta como `<id>.json` em **`plugins/AIBuilder/prebuilts/`** (somente o nível superior, sem subpastas):

```text
plugins/AIBuilder/prebuilts/
├── abrigo_madeira.json        <- seu modelo
├── LEIA-ME.md
├── PROMPT-EN.md
└── exemplo_abrigo.json.example
```

Depois rode `/builder reload` (ou reinicie o servidor). O plugin valida o arquivo, atualiza o catálogo automaticamente e lista com `/builder prebuilt list`.

## 3. Visualizar em 3D (HTML)

O plugin gera **`plugins/AIBuilder/prebuilts/preview/index.html`** automaticamente. Abra em qualquer navegador:

- Mostra a geometria compilada de todos os modelos (integrados e de usuário)
- Girar a vista, controle de altura, fontes de luz, visão noturna, botão EN/PT
- Arquivos recusados aparecem no topo com o motivo
- Atualiza automaticamente a cada 5 segundos quando um JSON muda em `prebuilts/`
- Modelos grandes podem usar uma amostra visual identificada; a construção nunca é reduzida

> **Teste agora:** uma cópia standalone do preview está incluída neste repositório wiki em [`preview-demo/`](https://github.com/ElitonVita/aibuilder-plugin.wiki/preview-demo) — baixe `index.html` e `data.js`, abra o `index.html` no navegador e você verá o exemplo `Abrigo de Madeira` abaixo renderizado ao vivo. (É um demo com dados fixos; no seu servidor o plugin gera o `data.js` sozinho.)

## 4. Construir no jogo

1. `/builder spawn` (ou selecione seu construtor)
2. Marque a área com a pá de diamante (clique esquerdo = canto 1, direito = canto 2)
3. `/builder <construtor> prebuilt <id>` e inspecione o preview
4. Confirme com `/builder <construtor> yes` — o NPC constrói bloco por bloco

## Exemplo completo (`abrigo_madeira`)

Este é exatamente o arquivo de `exemplo_abrigo.json.example` — um abrigo de madeira 5×5×6 com piso de pedra, paredes de tábuas, porta de carvalho e telhado de abeto:

```json
{
  "id": "abrigo_madeira",
  "title": "Abrigo de Madeira",
  "description": "5 x 5 x 6. Piso de pedra, paredes de tabua, porta de carvalho e telhado de abeto.",
  "category": "casas",
  "parts": [
    { "type": "box", "material": "STONE_BRICKS", "from": [0, 0, 0], "to": [4, 0, 4] },
    {
      "type": "walls",
      "material": "OAK_PLANKS",
      "from": [0, 1, 0],
      "to": [4, 1, 4],
      "height": 4,
      "openings": [ { "side": "south", "at": 2, "width": 1, "height": 2 } ]
    },
    { "type": "box", "material": "OAK_DOOR", "data": "minecraft:oak_door[facing=south,half=lower,hinge=left,open=false,powered=false]", "from": [2, 1, 4], "to": [2, 1, 4] },
    { "type": "box", "material": "OAK_DOOR", "data": "minecraft:oak_door[facing=south,half=upper,hinge=left,open=false,powered=false]", "from": [2, 2, 4], "to": [2, 2, 4] },
    { "type": "box", "material": "SPRUCE_PLANKS", "from": [0, 5, 0], "to": [4, 5, 4] },
    { "type": "box", "material": "CRAFTING_TABLE", "from": [1, 1, 1], "to": [1, 1, 1] },
    { "type": "box", "material": "GLOWSTONE", "from": [3, 4, 2], "to": [3, 4, 2] }
  ]
}
```

**Tipos de partes:** `box` (volume sólido), `walls` (anel fechado com aberturas), `wall` (linha reta), `roof_steps` (telhado escalonado). As partes são aplicadas em ordem — partes posteriores sobrescrevem as anteriores na mesma célula. Veja [[Modelos-PT]] para limites e regras de validação.

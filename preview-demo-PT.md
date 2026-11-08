# Demo do Preview 3D

[English](preview-demo) | **Português**

Uma cópia ao vivo e funcional do preview 3D de modelos do AIBuilder:

**→ https://elitonvita.github.io/aibuilder-plugin/preview-demo/**

Abra no navegador: você verá o exemplo `Abrigo de Madeira` renderizado em 3D. É possível girar a vista, cortar por altura, mostrar fontes de luz, ativar a visão noturna e alternar EN/PT.

## Sobre este demo

- Este é um **demo standalone** com dados fixos (o exemplo `abrigo_madeira` da página [[Modelos-Personalizados-PT]]).
- Em um servidor real, o plugin gera o mesmo preview automaticamente em `plugins/AIBuilder/prebuilts/preview/index.html` e regenera o `data.js` a partir da sua pasta `prebuilts/`.
- Os arquivos-fonte estão no repositório em [`docs/preview-demo/`](https://github.com/ElitonVita/aibuilder-plugin/tree/main/docs/preview-demo).

## Como funciona

O preview lê o `data.js` (lista de blocos por modelo), renderiza uma vista 3D isométrica num canvas e atualiza a cada 2 segundos. Os halos de luz são apenas indicações visuais — não simulam a iluminação ou o brilho do Minecraft.

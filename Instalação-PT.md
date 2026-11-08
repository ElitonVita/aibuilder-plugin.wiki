# Instalação

[English](Installation) | **Português**
## Requisitos

- Servidor **Paper** (desenvolvido e testado no Paper 26.3; `api-version: '1.21'`)
- **Java 25**
- Sem dependências obrigatórias. **Opcionais:** GriefPrevention (proteção de claims), CoreProtect (histórico de blocos), chave de API OpenRouter (apenas para construções de IA personalizadas)

## Instalação passo a passo

1. Coloque `AIBuilder-1.0.0.jar` na pasta `plugins/` do servidor.
2. Inicie o Paper. O plugin cria `plugins/AIBuilder/` (com `config.yml`, `languages/`, `prebuilts/` e o kit de documentação do jogo).
3. Configure (opcional): edite `plugins/AIBuilder/config.yml`. Defina `language: EN` ou `PT` e rode `/builder reload`.
4. Para construções de IA personalizadas, adicione sua chave OpenRouter (ver abaixo).

## Construções de IA (OpenRouter)

Edite `plugins/AIBuilder/config.yml` no seu servidor:

```yaml
api-key: YOUR_O..._KEY      # mantenha privada; custa por requisição (cobrado pela OpenRouter)
model: deepseek/deepseek-v4-flash-0731
```

Depois rode `/builder reload` e converse com o construtor no chat:

```text
/builder spawn
/builder alfred zone set1
/builder alfred zone set2
@alfred build a small stone cottage with a garden
/builder alfred yes
```

Sem chave, o chat de IA explica como configurar uma; os modelos integrados e todas as outras ferramentas não-IA continuam funcionando. O valor `model` é o identificador do modelo do provedor — defina o ID exato disponível na sua conta. Controles parentais (`parental.allowed-hours`, `parental.daily-limit`) se aplicam apenas a pedidos de IA.

## Atualização

Para um servidor Paper em execução, coloque o JAR da atualização na pasta `plugins/update/` configurada usando o nome de arquivo do JAR ativo. O Paper ativa no próximo restart normal. Mantenha um JAR ativo do AIBuilder. Faça backup do JAR atual, da configuração e dos arquivos de idioma personalizados antes de atualizar.

## Idiomas

`language: EN` ou `language: PT` controla todos os menus, submenus, chat, tooltips, botões de confirmação, diálogos nativos e rótulos de progresso. Na primeira inicialização o plugin cria `plugins/AIBuilder/languages/en.yml` e `pt.yml`. Edite os valores UTF-8 e rode `/builder reload`; preserve argumentos numerados como `{0}`. Atualizações adicionam chaves faltantes sem substituir valores personalizados. Arquivos inválidos ou placeholders usam os padrões internos e registram um diagnóstico. A sintaxe dos comandos em inglês é independente dos rótulos traduzidos; IDs de projeto/modelo e nomes de jogadores permanecem dados.

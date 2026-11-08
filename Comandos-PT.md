# Comandos

[English](Commands) | **Português**

Todos os comandos podem começar com `/builder`, `/aibuilder` ou o alias legado `/construtor`. Um comando pode mirar um construtor pelo nome, ex.: `/builder alfred status`. Sem nome, usa o construtor selecionado. Nomes: Alfred, Bruce, Clark, Diana e Tony. Pedidos por chat usam `@<nome-do-construtor> <pedido>`.

| Comando | Uso |
|---|---|
| `spawn` | Criar um construtor na sua localização e selecioná-lo |
| `list` | Listar seus construtores e o status deles |
| `select <nome>` | Selecionar um dos seus construtores |
| `menu` | Abrir o menu clicável (sem argumentos também abre) |
| `help` | Mostrar comandos e exemplos |
| `settings` | Mostrar dicas de configuração no chat |
| `settings language EN\|PT` | Mudar o idioma da interface (somente operador) |
| `reload` | Recarregar config e modelos internos/de usuário (somente operador) |
| `delete` | Remover um construtor ocioso e sua ferramenta (registros salvos são mantidos) |
| `status` | Mostrar posição, fila, área selecionada e estado da construção |
| `tool` | Pegar a pá de seleção; clique esquerdo = canto 1, direito = canto 2 |
| `yes` | Confirmar um plano pendente |
| `cancel` / `no` | Cancelar pedido, preview ou operação em execução; blocos colocados são mantidos e a construção ativa é salva |
| `stay` / `follow` | Parar de seguir / caminhar atrás do dono (uma construção confirmada continua em modo Stay) |
| `stop` | Cancelar trabalho na fila, descartar plano pendente e pausar a construção atual |
| `call` / `call all` | Trazer seu(s) construtor(es) para perto de você em um local seguro; pausa o trabalho (retome com Follow ou Build > Continue) |
| `distance <4..64>` | Definir a distância máxima do dono em blocos |
| `zone set1\|set2\|show\|clear` | Marcar, ver ou remover a área de construção |
| `terrain inspect` | Ler o terreno selecionado sem mudar blocos |
| `terrain clean` | Preview e remoção apenas de vegetação classificada (grama/plantas, troncos e folhas, flores, trepadeiras, musgo); confirme com `terrain clean yes` |
| `terrain level` | Preview de nivelamento para a altura de superfície mais comum; a vegetação é limpa antes no mesmo plano confirmado |
| `terrain cancel` | Parar o trabalho de terreno. Alterações já aplicadas permanecem |
| `terrain deep clean\|level` | Limpeza/nivelamento profundo opcional, somente operador (exige `terrain.deep-clean.enabled: true`; remove estruturas, líquidos e bedrock dentro da caixa) |
| `prebuilt list` / `prebuilt <id>` | Listar ou selecionar um modelo integrado ou importado sem IA |
| `orientation north\|south\|east\|west\|original` | Definir a direção de entrada de modelos integrados futuros |
| `build` | Mostrar o progresso da construção ativa |
| `build save` | Salvar a construção aberta e pausar sua fila (retome com `build continue [nome]`) |
| `build continue [nome]` | Continuar uma construção salva nomeada pelo chat, ou abrir o menu de construções inacabadas |
| `build speed [on\|off]` | Modo rápido somente operador: o construtor paira no lugar e pula verificações de deslocamento físico (verificações de área, material, claim, borda do mundo, spawn e proteção continuam valendo) |
| `build undo` | Remover com segurança blocos inalterados colocados pela construção aberta, quando habilitado |
| `build finish` | Fechar a construção atual; pedidos posteriores iniciam uma nova construção |
| `project corner1\|corner2\|save <nome>\|list\|place <nome>` | Salvar e colocar um projeto de blocos criado pelo jogador |
| `mission` | Ver progresso de missão e recompensas ganhas |
| `parent hours\|limit\|history` | Configurar controles parentais (somente operador; legado: `pais`) |

## Exemplos

```text
/builder spawn
/builder alfred zone set1
/builder alfred zone set2
/builder alfred prebuilt casa_moderna
/builder alfred yes
/builder settings language EN
@alfred build a small stone cottage with a garden
```

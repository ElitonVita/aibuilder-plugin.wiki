# Segurança e comportamento

[English](Safety) | **Português**

- Somente o dono do construtor ou um operador pode controlá-lo. A permissão global `aibuilder.use` tem padrão para operadores; conceda de propósito se jogadores comuns puderem usá-lo.
- Trabalhos gerados por IA são verificados quanto a dimensões, materiais, área, orçamento de blocos e proteções do servidor. Jogadores confirmam cada plano antes de ele rodar.
- Zonas de construção, altura/bordas do mundo e a exclusão de spawn continuam valendo. Claims do GriefPrevention permanecem protegidos; uma integração de claim quebrada falha fechada.
- Sem CoreProtect, o plugin não distingue terra/grama/pedra colocadas por jogadores de terreno natural. O padrão permite remover terreno/vegetação natural somente dentro da seleção confirmada; defina `allow-break-without-coreprotect-in-selection: false` para comportamento totalmente conservador.
- Limpeza/nivelamento de terreno usa preview e confirmação. Uma operação cancelada mantém as alterações já feitas. Deep clean é somente para operador, desligado por padrão, e pode remover estruturas dentro da caixa selecionada; eventos de proteção ainda podem impedir algumas edições.
- Stay pausa o seguir, mas não cancela uma construção confirmada. Follow usa caminhada física limitada; não teleporta. O comando Call teleporta para um local seguro e pausa o trabalho sem apagar a fila.
- Se o construtor fica na rota "caminhando até a construção" sem se mover por 8 segundos, ele inicia a mesma saída física e retoma o bloco pendente depois de se mover para longe. Isso não descarta a ação na fila.
- Undo só mira blocos registrados que ainda correspondem ao trabalho do construtor. Preserva blocos que mudaram ou estão agora protegidos; não é um rollback geral do mundo.
- Aparência, movimento, iluminação e física de blocos do NPC dependem da versão do Paper e de outros plugins. O preview não é um screenshot do Minecraft. Teste estruturas importantes em uma área segura.
- Blueprints grandes podem exceder memória do servidor, limites configurados, altura do mundo, cotas de ação ou tempo prático de construção. Aumentar um limite do plugin não aumenta a altura do mundo nem a capacidade do servidor.

## Relatório de segurança

Para vulnerabilidades, consulte o [SECURITY.md](https://github.com/ElitonVita/aibuilder-plugin/blob/main/SECURITY.md) do repositório.

# Modelos

[English](Models) | **Português**
## Modelos integrados (sem chave de IA)

Compilados no plugin e funcionam imediatamente:

| ID | Nome |
|---|---|
| `casa_campo` | Country Cottage |
| `casa_moderna` | Modern House |
| `cubo_moderno` | Modern Cube Home |
| `casa_rasa` | Ranch House |
| `arvore_gigante` | Giant Oak Tree |
| `predio_moderno_3_andares` | Modern 3-Story Building |
| `casa_na_arvore` | Treehouse |

## Pacotes extras (download)

Além dos 7 modelos integrados, o release inclui **57 construções extras** em pacotes baixáveis (ver `publication/prebuilt-packs/`):

| Pacote | Construções |
|---|---:|
| Monumentos-do-Mundo-Volume-1 | 16 monumentos (Coliseu, Torre Eiffel, Taj Mahal, …) |
| Reinos-Medievais-Volume-1 | 16 construções medievais (castelos, abadias, mercado da guilda, …) |
| Vila-Viva-Volume-1 | 16 construções de vila (padaria, taverna, moinho, …) |
| Casas-Village-Volume-1 | 7 casas de vila por bioma |
| Castelos-e-Casas-Volume-1 | 2 (Castelo da Cinderela, Modern Cube Home) |

**Como usar um pacote (operador do servidor):**

1. Extraia o zip.
2. Copie os arquivos `.json` — somente o nível superior, sem subpastas — para `plugins/AIBuilder/prebuilts/`.
3. Rode `/builder reload` e depois `/builder prebuilt list` para ver o `id`, título e área necessária de cada construção.
4. No jogo: marque uma área e use `/builder <nome-do-construtor> prebuilt <id>` e confirme.

Cada pacote contém os arquivos JSON, seu próprio `README.md` (EN/PT), `manifest.json`, `LICENSE-MIT.txt` e um arquivo `.sha256` para verificar integridade. O inventário completo está em `publication/prebuilt-packs/INVENTARIO.md`.

## Limites dos modelos de usuário

Máximo de **256 modelos de usuário por servidor** (`prebuilt.max-user-models`), tamanho de arquivo até `construction.max-file-bytes` (padrão 64 MiB), altura até 100 blocos. **Somente blocos sólidos completos** — portas, camas, escadas, lajes, tochas, tapetes, plantas e líquidos não são suportados pelo executor. As coordenadas são relativas ao canto mínimo da área marcada. Arquivos com `id` repetido são ignorados; JSON inválido é registrado no log e ignorado.

## Criando seus próprios modelos

Coloque um arquivo JSON em `plugins/AIBuilder/prebuilts/` seguindo o formato documentado no `prebuilts/LEIA-ME.md`, `PROMPT-EN.md` gerados e no arquivo de exemplo `exemplo_abrigo.json.example` (copiado com o plugin na primeira execução). O plugin valida os arquivos e atualiza o catálogo automaticamente.

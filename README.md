# Token Palette

**PT-BR · [English below](#english)**

Como mestre, arraste uma criatura de um compêndio de D&D 5e para a cena e escolha a aparência do token. A ficha continua vindo do compêndio que você arrastou; só a aparência do token na cena muda.

## Uso de IA

Este módulo foi desenvolvido com o auxílio de ferramentas de programação com IA, incluindo OpenAI Codex e Neon 4. Esse apoio incluiu escrever código, investigar bugs e preparar a documentação técnica. O responsável pelo módulo orienta o desenvolvimento e cuida das versões publicadas e da manutenção.

O módulo não usa IA durante o jogo. O seletor de arte foi testado no Foundry VTT 14.368 com D&D 5e 6.1.1.

## Demonstração / Demo

![Token Palette: the Ape picker offers Monster Manual, Player’s Handbook, and SRD 5.2 artwork while keeping the Monster Manual actor sheet.](docs/media/token-palette-ape.gif)

*O Ape com três aparências e a mesma ficha. / Three looks for the Ape, with the same actor sheet.*

<details>
<summary>Variantes do Gigante das Nuvens / Cloud Giant variants</summary>

![Cloud Giant in Foundry VTT, showing two Monster Manual variants and one SRD 5.2 option.](docs/media/token-palette-cloud-giant.webp)

</details>

## Como usar

1. Instale o módulo no Foundry em **Add-on Modules → Install Module**, usando o [link do manifesto](https://github.com/EasyModules/token-palette/releases/latest/download/module.json).
2. Ative **Token Palette** em um mundo D&D 5e.
3. Como mestre, arraste uma criatura de um compêndio compatível para a cena. Quando houver mais de uma aparência, escolha a sua e confirme.

O módulo procura arte no SRD 5.2, no SRD 5.1 e nos compêndios oficiais do **Manual dos Monstros**, do **Livro do Jogador** e do **Guia do Mestre**. Os livros são opcionais e suas artes não vêm no ZIP. Quando não há alternativa, o token mantém a arte de origem e o mestre recebe uma notificação temporária.

Nas configurações do módulo, você também pode escolher **Usar arte do SRD automaticamente** para criaturas arrastadas do Manual. A ordem é SRD 5.2, SRD 5.1 e, se nenhum tiver alternativa, a arte de origem. No modo padrão, as variantes têm cartões separados. Artes iguais nos dois SRDs aparecem uma vez. Arquivos idênticos entre livros também compartilham um cartão quando a configuração visual é a mesma. Use **Enter** para confirmar a variante selecionada e **Esc** para cancelar.

Requer Foundry VTT v14 e D&D 5e 6.1 ou posterior. Testado no Foundry 14.368 com D&D 5e 6.1.1.

Uso gratuito, inclusive em mesas pagas e transmissões. Veja a [licença](LICENSE) para os termos completos.

## English

As GM, drag a creature from a D&D 5e compendium onto the scene and choose how its token looks. The actor sheet still comes from the compendium you dragged it from; only the token's appearance changes.

### AI Disclosure

This module was developed with assistance from AI coding tools, including OpenAI Codex and Neon 4. That assistance included writing code, debugging, and drafting technical documentation. The maintainer directs development and is responsible for releases and ongoing maintenance.

The module does not use AI at runtime. The token picker was tested in Foundry VTT 14.368 with D&D 5e 6.1.1.

### Installation and usage

1. In Foundry, go to **Add-on Modules → Install Module** and paste the [manifest URL](https://github.com/EasyModules/token-palette/releases/latest/download/module.json).
2. Enable **Token Palette** in a D&D 5e world.
3. As GM, drag a creature from a supported compendium onto the scene. If there is more than one appearance, choose one and confirm.

The picker checks SRD 5.2, SRD 5.1, and the official **Monster Manual**, **Player’s Handbook**, and **Dungeon Master’s Guide** compendiums. The books are optional and their art is not included in the ZIP. If no alternative is available, the token keeps its original art and the GM receives a temporary notification.

In the settings, you can also automatically use SRD art for creatures dragged from the Monster Manual. This mode prefers SRD 5.2, falls back to SRD 5.1, and keeps the original art if neither has a match. The default picker shows each available variant on its own card. The same SRD art is shown once, and identical files across official books share a card when their visual settings match. Press **Enter** to confirm your selection or **Esc** to cancel.

Requires Foundry VTT v14 and D&D 5e 6.1 or later. Tested on Foundry 14.368 with D&D 5e 6.1.1.

Free to use, including in paid games and streams. See the [license](LICENSE) for full terms.

**Ajuda / Support:** [GitHub Issues](https://github.com/EasyModules/token-palette/issues) · [Changelog](CHANGELOG.md) · [Releases](https://github.com/EasyModules/token-palette/releases)

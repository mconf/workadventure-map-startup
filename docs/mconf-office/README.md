# O escritório virtual da Mconf

É o mapa de trabalho da Mconf no WorkAdventure: o lugar onde a empresa, que trabalha a distância, se encontra todos os dias. Não é um produto nem um mapa de demonstração; os requisitos daqui são os da nossa equipe.

Estes documentos são a fonte; o mapa é um resultado deles. Quem quer mudar o escritório muda primeiro o que ele precisa ter, e depois o desenho. Com isso dá para refazer o mapa, testar outra planta ou sair do Tiled sem perder o que já foi decidido.

```
requirements.md + spaces.yaml       o que o escritório precisa ter, e por quê
          │
          ▼
mconf-office-3.tmj                  um desenho que atende a isso
          │
          ▼
current-map.md + img/               onde cada coisa ficou nesse desenho
```

| Arquivo | Responde | Muda quando |
|---|---|---|
| [`requirements.md`](requirements.md) | Que regras todo mapa do escritório segue, e o que ainda não foi decidido | Aparece ou cai uma necessidade |
| [`spaces.yaml`](spaces.yaml) | Que espaços existem, de quem são, para que servem. Lido por pessoas e por scripts | Um espaço entra, sai ou muda de uso |
| [`style-guide.md`](style-guide.md) | Como o mapa parece: cores, pisos, paredes, escala | Uma escolha de aparência passa a valer para todo desenho |
| [`current-map.md`](current-map.md) | Onde fica cada lugar no mapa publicado | O `.tmj` publicado muda |
| [`ideas.md`](ideas.md) | O que já foi sugerido e ainda não foi decidido, e o que já foi tentado sem dar certo | Alguém dá uma ideia, uma ideia vira requisito, ou uma tentativa não fica boa |
| [`decisions/`](decisions/) | Por que o escritório é assim | Uma decisão que alguém poderia querer desfazer |
| [`catalog/`](catalog/) | Que plantas e objetos dos pacotes já foram separados para uso | Entra um objeto novo |

## Como propor uma mudança

- **Tenho uma ideia:** uma linha em `ideas.md`, sem precisar desenhar nada.
- **Preciso de algo novo:** requisito em `requirements.md` ou espaço em `spaces.yaml`, com o motivo.
- **Quero mudar o desenho:** o PR do mapa diz qual requisito atende (`R5`, `R12`) e atualiza `current-map.md`.
- **Quero uma planta nova:** o desenho em discussão fica fora daqui até ser publicado. Ele começa em `requirements.md` e `spaces.yaml`, e pode aproveitar o que está em `ideas.md`.

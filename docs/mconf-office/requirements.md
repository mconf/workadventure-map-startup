# Requisitos do escritório virtual da Mconf

O que o mapa de trabalho da Mconf precisa ter. Vale para qualquer versão dele, não só para a atual, e não para mapas de clientes ou de produto. Os números são fixos: requisito que cai sai da lista e o número não é reusado. A lista de espaços, com setor, time e tema, está em [`spaces.yaml`](spaces.yaml).

## Para que serve

É o escritório de uma empresa que trabalha a distância: reuniões, Laboral (a ginástica em grupo), apresentações, café e trabalho lado a lado. O que ele dá e um link de reunião não dá é entrar e ver onde as pessoas estão.

## Quem usa

| Setor | Times |
|---|---|
| Dev | Live, Portal, Ops, Design, Suporte |
| Negócios | Produto, Comercial, CS, Marketing |
| Administrativo | Administração, Financeiro, RH, DP, Diretoria |

## Ver as pessoas

**R1. Um andar só.** O escritório inteiro fica num mapa só, com tudo perto o bastante para ver quem está indo para onde, inclusive as salas experimentais. Somos de 30 a 35 pessoas: dividir em andares ou em mapas diferentes não se justifica e acaba com a principal vantagem do escritório. Pode ser revisto se o uso mudar.

## Lembrar a sede

**R2. Manter o que remete à sede de verdade.** Hoje são a Copa laranja, que segue as janelas reais, e a sala azul, que existem na sede e não mudam; a lista pode crescer. Um mapa novo pode mudar tudo em volta delas.

## Salas

**R3. Salas de reunião temáticas, sem dono no mapa.** Cada sala tem um tema pensado em volta de um ou mais times, com detalhes que lembram esses times e nunca o nome deles. No mapa a sala é de quem chegar: nada mostra de que time ela é. A exceção é a Sala 4, a curinga do Live, que abre sempre a mesma reunião em vez de passar pelo Portal. As salas que já existem mantêm o tema, com assets melhores; as novas ganham tema novo, e os times podem opinar nele. Pode ser revisto se o uso mudar.

**R4. Lugar para sentar, do jeito do tema.** Toda sala tem onde sentar, e a forma muda com o tema, como banquinhos na parede de uma sorveteria ou camas numa sala de terror; são exemplos, não modelo. A mesma mesa no meio de todas as salas apaga a diferença entre elas. A sala é cheia de coisas do tema e continua fácil de andar: da porta até onde se senta, o caminho é livre.

**R5. Toda sala tem letreiro na porta,** com o nome dela, inclusive as pequenas.

**R6. Pelo menos um auditório,** onde a empresa inteira se reúne: apresentações, discussões, mesas-redondas, painéis, apresentações de fora. Pode haver mais de um.

**R7. Um lugar para o Laboral,** com tema de exercício.

**R8. Salas para reunião com cliente e conversa a dois.** Usam um servidor de reunião diferente do das outras salas. São pequenas, e a placa deixa claro que são diferentes.

**R9. Salas de teste dos desenvolvedores do Live.** Um conjunto de salas ligadas ao Portal, tantas quantas são usadas ao mesmo tempo. Quem entra abre pelo Portal a sua sala, ligada ao seu servidor de teste.

**R10. Sala de plugins.** Uma reunião do Live com todos os plugins de teste ligados, inclusive os que não estão prontos, para qualquer pessoa experimentar. É a sala de brinquedos do escritório, e a aparência diz isso: piscina de bolinhas, brinquedos. Quem entra sabe que ali as coisas podem falhar.

## Silêncio

**R11. Áreas de silêncio, onde ninguém é puxado para uma conversa.** A Copa laranja é uma delas, e há pelo menos mais uma dentro do prédio. São várias, de tipos diferentes, e bem espalhadas pelo mapa, para sempre haver uma perto. Uma placa marca cada uma, menos onde o próprio lugar já diz, como um banheiro. Hoje, por exemplo: chegada, parte do jardim, sala de música e banheiros.

## Chegada e área externa

**R12. A chegada é área de silêncio,** perto da entrada, e de lá se vê para onde ir.

**R13. Caminhos principais livres.** Decoração, carro ou canteiro não fecham nem estreitam a passagem entre a chegada e os lugares.

**R14. Áreas bem delimitadas.** Cada área, dentro e fora do prédio, tem limite claro e entrada definida: dá para ver onde ela começa e por onde se entra.

## Andar pelo mapa

**R15. Corredor não passa por dentro de sala.** Quem pisa na área de uma sala entra na reunião.

**R16. Caminhar custa tempo.** Comparar a distância média até as salas antes de trocar a planta. Uma ala longe da chegada ganha uma entrada própria ou um atalho.

**R17. Todo lugar é alcançável a pé,** e as portas têm pelo menos 2 tiles de largura.

## Fora das reuniões

**R18. Áreas abertas para quem está fora de reunião.** Lugares sem reunião onde as pessoas trabalham e ficam entre uma conversa e outra, à vista de quem passa. Mesas e cadeiras para trabalhar, sem ser uma sala fechada.

**R19. Lugar de convivência.** Uma copa ou praça onde se entra para conversar sem marcar, como no café de um escritório, e encontra quem está lá.

## Em aberto

1. Os times em volta de cada sala, em `spaces.yaml`, são uma primeira versão.
2. Quantas salas o conjunto de R9 precisa: o máximo usado ao mesmo tempo, estimado em 6.
3. Onde fica a chegada de R12: na calçada, antes da porta, ou logo depois dela. Na calçada, cada ida a uma sala fica mais longa.
4. Como as salas de R8 chegam ao servidor delas: uma segunda ponte com o Portal ou um ambiente por sala.
5. Que servidor do Live atende a sala de plugins (R10), e quem mantém os plugins de teste nele.

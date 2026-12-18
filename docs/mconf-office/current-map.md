# O mapa publicado do escritório

`mconf-office-3.tmj`, 72×46 tiles de 32 px.

![Mapa publicado com a grade](img/current-map.webp)

## Como apontar um lugar

Cada bloco da grade tem 2×2 tiles: letra na horizontal, número na vertical. Para ser mais exato, diga o canto do bloco, como em "B9, superior direito". Em tiles, `coluna = x // 2` e `linha = y // 2 + 1`.

## Lugares

| Lugar | Onde | O que tem |
|---|---|---|
| Laboral | A1:E6 | academia |
| Jardim | A7:E23 | trilha, lago, árvores. O arco de folhas em D12:E13 abre a página inicial do Portal. Silêncio a partir da linha 16 |
| Auditório | F1:M11 | palco e fileiras de cadeiras |
| Sala azul | F11:N15 | símbolo do Elos no chão |
| Sala de Reuniões | F16:I22 | mesa comprida |
| Mesas ao lado da Sala de Reuniões | J19:M21 | trabalho |
| Sala 1 | N1:R8 | sala de reunião |
| Sala 2 | S1:V8 | mercadinho |
| Sala 3 | W1:AA8 | prisão |
| Sala 4 | AB1:AE8 | terror |
| Sala 5 | AF1:AJ8 | sorveteria |
| Corredor | N9:AJ10 | passa em frente às Salas 1 a 5 |
| Praça | N11:V15 | logo da Mconf em R11:S13, onde as pessoas chegam; só o logo é silencioso |
| Copa | Q16:U19 | decorada como Copa do Mundo |
| Banheiros | P16:Q19 e U16:V19 | um de cada lado da Copa. As áreas abrem um chatbot que não existe mais |
| Copa laranja | P20:V23 | mesas redondas |
| Sala principal de trabalho | W11:AD23 | a maior; cesta de basquete em W11 |
| Sala de música | AE11:AJ18 | bateria, guitarra, sinuca, sofá. Silêncio |
| Sala do Portal | AE18:AJ23 | trailer e camping |

## Reuniões e placas

- Salas com `opens: portal` em `spaces.yaml` são zonas `openWebsite` da ponte `worka-portal-bridge`, com o endereço `/zone/<id>`. A ponte aceita qualquer id: sala nova só precisa do endereço.
- Salas com `opens: bbb` são zonas `bbbMeeting`. Só elas têm link de gravação no chão; as outras usam a página do Portal, pelo arco do jardim.
- Zona `openWebsite` precisa de `silent: true`. Ao contrário da `bbbMeeting`, ela não desliga a conversa por proximidade.
- As placas são objetos `website` na camada `Signs`, com `public/sign.html`. Vazia, a sala está livre; ocupada, mostra o nome da reunião e um brilho vermelho embaixo.
- O mapa não tem camada `start`: as pessoas chegam no centro exato dele, que é o logo só por coincidência. Mudar o tamanho do mapa muda a chegada, a não ser que se crie a camada.

## Repetição das salas

As Salas 1 a 5 se repetem a cada 9 tiles. Na sala `n`, o interior vai de x `27 + 9(n-1)` a `34 + 9(n-1)`, y 2 a 14; a divisória fica em x `35 + 9(n-1)`; a porta, nos tiles 2 e 3 do interior; a parede da frente, em y 15 e 16. Uma sala nova à direita é esse bloco, 9 tiles adiante. Os números pintados no chão só existem até 5 nos tilesets.

<div align="center">

<img src="https://img.shields.io/badge/N-Nesl-34d399?style=for-the-badge&labelColor=08090a" alt="Nesl" height="42">

# nesl-dados

**O meta do League of Legends, em números.**<br>
Os dados que o app **Nesl** usa para montar builds de verdade, tiradas de partidas de elo alto.

![Elo](https://img.shields.io/badge/elo-Esmeralda%2B-34d399?style=flat-square&labelColor=0f1211)
![Fila](https://img.shields.io/badge/fila-Ranqueada%20Solo%2FDuo-34d399?style=flat-square&labelColor=0f1211)
![Regiões](https://img.shields.io/badge/regi%C3%B5es-KR%20%C2%B7%20EUW%20%C2%B7%20NA%20%C2%B7%20BR-34d399?style=flat-square&labelColor=0f1211)
![Por patch](https://img.shields.io/badge/meta-60.000%20partidas%20por%20patch-34d399?style=flat-square&labelColor=0f1211)
![Dados pessoais](https://img.shields.io/badge/dados%20pessoais-nenhum-34d399?style=flat-square&labelColor=0f1211)

</div>

---

## O que é isto

O **Nesl** é um ajudante leve para o LoL, no estilo do Blitz e do Porofessor, que pesa bem menos
no computador. Na seleção de campeões, ele monta runas, itens e feitiços **adaptados ao time
inimigo**.

Para essas builds acompanharem o meta, um único computador lê partidas ranqueadas pela
**API oficial da Riot**, soma o que cada campeão usou e publica o resultado aqui. Todos os outros
Nesl baixam estes arquivos sozinhos, a cada 6 horas, sem precisar de chave nenhuma.

```
 Partidas de elo alto ──► Nesl coletor ──► nesl-dados (aqui) ──► Nesl dos amigos
     (API da Riot)          soma tudo         publica a cada 2 h      baixa a cada 6 h
```

## O que tem em cada arquivo

| Arquivo | O que guarda |
| --- | --- |
| `atual.json` | O patch mais recente, quantas partidas ele já tem e quando foi atualizado. |
| `<patch>.json` (ex.: `16.24.json`) | As contagens de cada campeão em cada rota. |

Para cada **campeão × rota** existe um par `[jogos, vitórias]` de cada:

| | |
| --- | --- |
| 🔮 **Runas** | página completa: árvore, 6 runas e 3 fragmentos |
| ✨ **Feitiços** | o par de feitiços |
| 🛒 **Primeira compra** | os itens comprados no início |
| ⚔️ **Itens** | itens completos e a ordem dos 3 primeiros |
| 👢 **Botas** | qual bota foi feita |
| ⌨️ **Habilidades** | a ordem de maximizar Q, W e E |
| 🆚 **Confrontos** | resultado contra cada oponente de rota |

Com isso o Nesl calcula a **taxa de escolha** e a **taxa de vitória** de cada opção.
O que aparece em menos de 1% das partidas fica de fora, para os arquivos ficarem pequenos.

## Privacidade

> **Não há nada pessoal aqui.** Nenhum nome de invocador, nenhum identificador de conta,
> nenhum histórico de jogador. Só números somados de milhares de partidas.

## Segurança

Este repositório é **público para ler** e **fechado para escrever**. O que protege quem usa o Nesl:

| Risco | Proteção |
| --- | --- |
| Alguém alterar os dados | Só o dono publica, com um token que **só escreve neste repositório** e só nos arquivos (nada de configurações, nada de outros repositórios). O ramo `main` não pode ser apagado nem reescrito. |
| Um arquivo adulterado atacar quem baixa | O Nesl **confere cada arquivo**: só aceita números e nomes no formato esperado e joga fora todo o resto. A janela do Nesl também bloqueia qualquer código que não seja dela. |
| Nome de patch falso gravar arquivo fora do lugar | O Nesl só aceita nomes como `16.24`. Barras e `..` são recusados. |
| Vazar uma chave por engano | A **varredura de segredos** do GitHub está ligada e bloqueia o envio de chaves e tokens. A chave da Riot nunca sai do computador do dono. |
| Expor dados de alguém | Não há nomes, contas, e-mails nem históricos. As publicações saem com o endereço anônimo do GitHub. |
| Pesar no jogo | O Nesl não usa a internet durante a partida. |

Achou um problema de segurança? Veja [SECURITY.md](SECURITY.md).

## Como os arquivos são atualizados

- Automaticamente, pelo Nesl coletor. **Não edite à mão.**
- A coleta **para durante as partidas** do dono do coletor, para não pesar no ping.
- No começo de um patch novo, enquanto há poucas partidas, o Nesl usa os dados do patch anterior.

---

<sub>Nesl isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or
anyone officially involved in producing or managing Riot Games properties. Riot Games, and all
associated properties are trademarks or registered trademarks of Riot Games, Inc.</sub>

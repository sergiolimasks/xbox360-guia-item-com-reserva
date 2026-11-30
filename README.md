# cor360 + xbGuard: onde fica o "Ajuste de imagem"

Se você usa o plugin **cor360** (ajuste de imagem por jogo no Xbox 360) junto com o **xbGuard**, a linha
**"Ajuste de imagem"** some da aba Início do guia. Ela não sumiu: está em **Configurações › Preferências**.

Isso é normal. Não é defeito, e quem muda o lugar é o próprio cor360, não o xbGuard.

## Por que muda de lugar

O cor360 coloca a linha **"Ajuste de imagem"** em um lugar só do guia (botão Xbox):

1. **Primeiro tenta a aba Início.** A linha só entra se ainda houver espaço embaixo do último item da aba.
2. **Se a aba Início estiver cheia, vai para Configurações › Preferências.** Essa página tem poucos itens e meia
   tela livre, então lá sempre cabe.

O xbGuard enche a aba Início com os itens dele. Sem espaço, o cor360 usa o lugar reserva.

| Situação | Aba Início | Onde fica "Ajuste de imagem" |
|---|---|---|
| Sem xbGuard | Tem espaço | Aba Início |
| Com xbGuard | Cheia | Configurações › Preferências |

## Como chegar lá com xbGuard

Botão Xbox › aba **Configurações** › **Preferências** › **Ajuste de imagem**.

## Como conferir no log

O cor360 grava um log na pasta do plugin: `LOG.TXT` (o do boot anterior fica em `LOG_ANTERIOR.TXT`).

Com xbGuard, depois de abrir o guia, aparece:

```
guia: aba Inicio cheia (fim ..., livre ate ...): sem linha ali
guia: linha "Ajuste de imagem" em Preferencias (y=...)
```

Sem xbGuard:

```
guia: linha "Ajuste de imagem" em aba Inicio (y=...)
```

Atenção: no fim do boot o log escreve `guia: pronto ("Ajuste de imagem" na aba Inicio)`. Essa frase é fixa e sai
antes do guia abrir, então não indica onde a linha ficou. Valem as linhas acima.

## Se a linha não aparece em lugar nenhum

Veja se existe o arquivo **`SEMGUIA.FLAG`** na pasta do plugin. O cor360 cria esse arquivo quando o Xbox trava
enquanto ele mexe no guia. A partir daí, por segurança, ele deixa o guia em paz. Para tentar de novo, apague
`SEMGUIA.FLAG` e reinicie o console.

## Detalhe técnico

- O cor360 intercepta a criação das telas do guia (`XuiSceneCreate` do XAM) e olha cada tela criada.
- Aba Início: cena `HomeTabSigned*`. Configurações › Preferências: cena `Options.xur`.
- Para saber se cabe, ele acha o último item visível da tela e calcula o espaço livre. A linha tem 28 de altura:
  se não couber, a tela é considerada cheia.
- Se a linha entrou na aba Início, a página Preferências não ganha outra. A linha fica num lugar só.

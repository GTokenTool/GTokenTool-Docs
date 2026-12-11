---
description: Gravar texto ou dados hexadecimais no calldata da transação, com uma carteira ou em lote com várias.
---

# Inscrição EVM: gravar texto nos dados da transação

A inscrição não chama contrato de cunhagem: ela coloca um trecho de texto UTF-8 ou de dados hexadecimais, como estão, no calldata da transação e envia para a própria carteira atual, com 0 de moeda nativa. A transação dar certo significa apenas que o dado foi para a chain; se a inscrição é válida, quem decide é o indexer do protocolo correspondente.

## Antes de começar

1. Abra a ferramenta de inscrição: [https://www.gtokentool.com/tool/inscriber?chainId=56](https://www.gtokentool.com/tool/inscriber?chainId=56) e, na barra do topo, escolha a rede onde o dado vai ficar.
2. Defina o conteúdo: texto comum, um JSON no estilo BSC-20 ou direto um calldata hexadecimal. O limite por inscrição é 64 KB, e quanto maior o conteúdo, mais Gas.
3. Para uma carteira só, basta conectar a carteira; para o lote com várias carteiras, importe ou gere as carteiras no cofre local da ferramenta. O custo é apenas o Gas on-chain, sem taxa de serviço da plataforma.

## Passo a passo

### 1. Escolha um modelo ou digite o conteúdo

No canto superior direito do cartão “Dados da inscrição”, alterne entre `Modo texto` e `Hexadecimal`. Em `Modelo de inscrição` há “Texto comum · Raw”, “Modelo BSC-20 Mint” e “JSON personalizado”; clicar em `Preencher modelo` coloca o conteúdo na caixa, e você ajusta como quiser. Abaixo do campo aparece a contagem de bytes em tempo real, por exemplo `59 bytes · limite de 64 KB por inscrição`.

<figure><img src="../../.gitbook/assets/en-tool-ins-data.png" alt=""><figcaption><p>Preencha um modelo ou escreva o conteúdo, com a contagem de bytes abaixo</p></figcaption></figure>

A página codifica em UTF-8 como está, sem reordenar o JSON e sem completar caracteres: o conteúdo vai para a chain exatamente como você escreveu.

### 2. Confira a prévia da transação

À direita, “Prévia da transação” lista tudo o que importa antes de assinar: carteira de envio, endereço de destino (a própria carteira atual), valor enviado `0 BNB`, saldo da carteira, Gas estimado e consumo de Gas, além do Calldata final e do hash do conteúdo.

<figure><img src="../../.gitbook/assets/en-tool-ins-preview.png" alt=""><figcaption><p>Confira o calldata final e o Gas estimado antes de assinar</p></figcaption></figure>

O `Copiar` no canto superior direito do Calldata serve para guardar uma cópia; o hash do conteúdo precisa bater com o dado que você confere em outro lugar.

### 3. Abra as configurações avançadas, se precisar

Em “Configurações avançadas” dá para preencher `Gas Price (Gwei)` (em branco, automático), `Gas Limit` (em branco, estimativa automática), `Número de execuções` (de 1 a 50 por carteira) e o atraso mínimo / máximo (em segundos); no modo em lote ainda há `Carteiras simultâneas` (de 1 a 5, com 1 por padrão, em sequência).

<figure><img src="../../.gitbook/assets/en-tool-ins-advanced.png" alt=""><figcaption><p>Configurações avançadas: Gas, execuções, atraso e simultaneidade</p></figcaption></figure>

### 4. Confira e inscreva

Clique em `Conferir e inscrever` e aparece a janela “Confirmar transação de inscrição”: carteira, rede, endereço de destino, valor enviado, tamanho do dado e o conteúdo completo que será gravado. Confirmando, clique em `Assinar e enviar` e valide na carteira.

<figure><img src="../../.gitbook/assets/en-tool-ins-confirm.png" alt=""><figcaption><p>A janela de confirmação mostra carteira, rede, tamanho e conteúdo completo</p></figcaption></figure>

## Resultado e cuidados

* Com a transação confirmada, o dado está no calldata dela; em “Histórico local” ficam o hash e o status, e `Copiar histórico` exporta o registro para conferência.
* Inscrição concluída não é o mesmo que Mint concluído. Se o ticker é o primeiro, qual o suprimento total e o saldo de cada holder, tudo isso é calculado pelo indexer do protocolo — a página não finge esse estado.
* Na mesma carteira, a ferramenta lê antes o nonce pendente e transmite em sequência com nonce + 1, esperando os recibos só no fim; se outra aba do mesmo navegador estiver inscrevendo, a página bloqueia a segunda execução.
* No lote com várias carteiras, cada uma assina a partir do cofre criptografado local, e a chave privada não é enviada; marque “Continuar com as outras carteiras após uma falha” para pular a que falhou e seguir.
* Depois de ir para a chain, o conteúdo não muda: compare o Calldata e o hash antes de enviar.

## Perguntas frequentes

### P: Por que o destino é a própria carteira?

**R:** Esse tipo de inscrição não tem contrato de cunhagem: o dado em si é o conteúdo da transação. Uma transação para você mesmo não transfere nada, só grava o calldata na chain.

### P: Preciso informar endereço de contrato?

**R:** Não. A ferramenta monta uma transação EVM comum, então basta o conteúdo, a carteira e a rede.

### P: No lote com várias carteiras, preciso confirmar uma por uma?

**R:** Não. No modo em lote, as carteiras do cofre assinam localmente e as transações são enviadas em sequência (ou na simultaneidade escolhida); a chave privada fica só na máquina e não é enviada.

### P: Qual o tamanho máximo de uma inscrição?

**R:** 64 KB por inscrição. Quanto maior o conteúdo, maior o calldata e maior o Gas; se passar do limite, o aviso aparece abaixo do campo.

## Conecte-se ao GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Comunidade no Telegram**: [Entre no grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [Acompanhe as novidades](https://x.com/gtokentool)
* **Documentação oficial**: [Ver documentação no GitBook](https://docs.gtokentool.com/)
* **Código aberto**: [Visite o repositório no GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Vídeos**: [Inscreva-se no canal do YouTube](https://www.youtube.com/@GTokenTool)

> **Aviso de risco e isenção de responsabilidade**
>
> O GTokenTool reserva-se o direito de modificar, alterar ou cancelar este aviso a qualquer momento, a seu exclusivo critério e por qualquer motivo, sem aviso prévio.
>
> As informações acima são apenas para referência; o GTokenTool não faz qualquer recomendação ou garantia sobre ativos virtuais, produtos ou promoções nesta plataforma. O preço dos ativos virtuais oscila muito e investir ou negociar ativos virtuais envolve riscos elevados. **Invista com cautela.**

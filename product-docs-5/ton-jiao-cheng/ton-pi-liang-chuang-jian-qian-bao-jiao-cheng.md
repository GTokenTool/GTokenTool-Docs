---
description: Gere endereços e chaves privadas de carteiras TON (V4R2) no próprio navegador e exporte em Excel.
---

# Como criar carteiras TON em lote

A ferramenta de criação em lote gera vários endereços e chaves privadas da TON de uma vez: informe a quantidade, clique em «Gerar carteiras» e os pares de chaves são criados no próprio navegador, com progresso em tempo real, possibilidade de parar a qualquer momento e exportação completa em Excel. É o jeito prático de preparar carteiras descartáveis antes de um envio ou de uma coleta em lote.

Não existe o limite de 500 por geração; gerar de novo substitui a tabela atual, sem acumular. Carteiras novas começam com 0 TON e precisam receber TON antes de fazer qualquer transação.

## Antes de começar

1. De preferência, desconecte a internet antes de gerar, reduzindo a exposição das chaves em ambiente conectado.
2. Defina a quantidade; não há teto fixo — comece com um lote pequeno e, para alguns milhares, gere em várias rodadas exportando cada uma.
3. Prepare um local offline (pendrive, computador sem rede); o Excel exportado é texto puro.
4. Entenda que o arquivo exportado equivale ao controle das carteiras: quem tem o arquivo pode movimentar os ativos desses endereços.

## Passo a passo

### 1. Abra a página de criação em lote

Abra: [https://ton.gtokentool.com/send?tab=2](https://ton.gtokentool.com/send?tab=2)

A página não pede conexão de carteira; basta informar a quantidade.

<figure><img src="../.gitbook/assets/ton-batch-wallets-open-2026-12.png" alt="Gerador de carteiras"><figcaption><p>Entrada do gerador de carteiras</p></figcaption></figure>

### 2. Informe a quantidade

Em «Informe a quantidade», digite quantas carteiras quer gerar. Não há o limite de 500; quanto maior o número, mais demora.

<figure><img src="../.gitbook/assets/ton-batch-wallets-count-2026-12.png" alt="Quantidade a gerar"><figcaption><p>Digite a quantidade no campo (destacado)</p></figcaption></figure>

### 3. Clique em gerar carteiras

Ao clicar em «Gerar carteiras», a página mostra «Gerando x / total» e uma barra de progresso, com a tabela se atualizando a cada 25 carteiras. Dá para clicar em «Parar» quando quiser, e as carteiras já geradas ficam.

<figure><img src="../.gitbook/assets/ton-batch-wallets-progress-2026-12.png" alt="Progresso da geração"><figcaption><p>Em destaque: progresso e botão «Parar»; abaixo, as carteiras geradas</p></figcaption></figure>

No fim, a tabela lista endereço e chave privada (frase de recuperação) de cada carteira; o próximo passo é exportar o Excel.

### 4. Exporte o Excel e guarde offline

Clique em «Exportar Excel» para baixar todas as carteiras geradas. O arquivo contém endereços e chaves privadas e é informação sensível em texto puro: guarde em local offline e nunca em drives na nuvem, histórico de conversas ou repositórios públicos.

Se for gerar outro lote, exporte o atual antes: o novo substitui a tabela em vez de acumular.

<figure><img src="../.gitbook/assets/ton-batch-wallets-export-2026-12.png" alt="Exportação em Excel"><figcaption><p>Em destaque: clique em «Exportar Excel» ao terminar</p></figcaption></figure>

## Resultado e cuidados

* A geração terminou quando a tabela mostra endereços e chaves privadas e o Excel pode ser exportado.
* Não há teto fixo de quantidade; gerar de novo substitui a tabela, sem acumular. Com muitos números, faça várias rodadas e exporte o Excel em cada uma.
* As chaves são geradas e guardadas localmente, sem upload da página; ainda assim, gere sem internet e mantenha o arquivo em um dispositivo offline.
* Carteiras novas não têm TON nem conta on-chain; é preciso depositar TON antes de enviar transações ou coletar ativos.

## Dúvidas frequentes

### P: As carteiras geradas são realmente minhas?

**R:** São. A chave privada é criada no navegador e quem a detém controla a carteira; a plataforma não guarda sua chave privada.

### P: Se eu perder o arquivo exportado, consigo recuperar?

**R:** Não. O arquivo exportado é a única prova para recuperar essas carteiras; perdido, não há como voltar — faça backup offline.

### P: Quantas carteiras posso gerar de uma vez?

**R:** Não há o limite de 500; o total real depende do navegador e do dispositivo. Comece com um lote pequeno e, para alguns milhares, gere em várias rodadas exportando cada Excel.

### P: As carteiras novas têm saldo?

**R:** Não. Elas começam com 0 TON e precisam receber TON de outra carteira antes de enviar qualquer transação.

### P: A chave privada vai para o servidor?

**R:** Não. A geração acontece no navegador e a chave não é enviada. Mas o arquivo exportado é texto puro, então cuide bem dele.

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

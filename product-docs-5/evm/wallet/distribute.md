---
description: Enviar o capital inicial em lotes, com valores aleatórios e intervalos irregulares, por várias carteiras intermediárias, para quebrar a ligação direta entre as transferências.
---

# Transferência anônima

A transferência anônima manda o capital inicial de um endereço com fundos para um lote de carteiras novas, mas não faz o mesmo endereço pagar cada carteira diretamente: o dinheiro passa por alguns endereços intermediários, com valores e intervalos aleatórios, e cada destino recebe uma transação própria. Isso enfraquece a associação óbvia de “uma transferência só e tudo junto”.

São três etapas: gerar as carteiras intermediárias → enviar o dinheiro → acompanhar o progresso.

## Antes de começar

1. A página das ferramentas de carteira EVM: [https://www.gtokentool.com/wallet/distribute?chainId=56](https://www.gtokentool.com/wallet/distribute?chainId=56).
2. A chave privada da carteira que paga, com BNB suficiente para o valor enviado, a taxa de serviço e o Gas de cada salto.
3. Os endereços que vão receber o capital inicial.
4. Quantidade de intermediárias: normalmente de 1 a 5; com valores altos ou mais cautela, aumente, mas cada intermediária extra custa mais um Gas e mais uma espera.

## Passo a passo

### 1. Gere as carteiras intermediárias

No STEP 01, informe a quantidade e clique em “Gerar 1 intermediária” ou gere pela quantidade. As intermediárias são criadas localmente, sem preparação prévia.

<figure><img src="../../.gitbook/assets/en-wallet-distribute-step1.png" alt=""><figcaption><p>STEP 01: informe a quantidade e gere as carteiras intermediárias</p></figcaption></figure>

Depois de gerar, a página mostra a frase de recuperação (seed). Confirme que salvou offline, marque “Já guardei a frase de recuperação” e siga.

<figure><img src="../../.gitbook/assets/en-wallet-distribute-generated.png" alt=""><figcaption><p>Guarde a frase de recuperação depois de gerar as intermediárias</p></figcaption></figure>

### 2. Envie o dinheiro

No STEP 02, preencha:

* **Chave privada da carteira que paga**: o endereço que tem o dinheiro agora.
* **Valor a enviar**: quanto sai dessa carteira; “Enviar tudo” esvazia a carteira.
* **Endereço de destino**: a carteira que vai receber o dinheiro no fim, ou o endereço de depósito da exchange.

A página mostra o Gas das intermediárias, a taxa de serviço, o Gas da carteira que paga e o valor estimado que chega.

<figure><img src="../../.gitbook/assets/wallet-distribute-step2.png" alt=""><figcaption><p>STEP 02: informe a carteira que paga, o valor e o endereço de destino</p></figcaption></figure>

### 3. Acompanhe o progresso

Clique em “Começar a enviar” e confirme transação por transação conforme a página pede. No STEP 03 você acompanha o progresso e o status de cada salto.

## Resultado e cuidados

* Cada endereço intermediário extra custa 0,0001 BNB, e o Gas de cada salto é cobrado à parte; em outra rede, são 0,0001 da moeda nativa.
* Mais intermediárias deixam o rastro mais difícil de amarrar, mas o processo fica mais lento e mais caro; de 1 a 5 costuma bastar.
* Isso reduz a associação de “transferência direta”, mas não existe anonimato absoluto on-chain: horários e valores habituais ainda podem ser analisados.
* A frase de recuperação das intermediárias precisa ficar offline; se ela se perder, a operação pode travar no meio e o dinheiro pode ficar preso nos endereços intermediários.

## Perguntas frequentes

### P: Dá para garantir que ninguém rastreia?

**R:** Não. O que a ferramenta reduz é a associação direta e óbvia; a análise on-chain ainda pode agrupar endereços por outras características.

### P: Quantas camadas de intermediárias?

**R:** Uma costuma bastar: o dinheiro entra na intermediária e sai distribuído a partir dela. Mais camadas deixam tudo mais lento e mais caro.

### P: Como é cobrado?

**R:** 0,0001 BNB por endereço intermediário, mais o Gas de cada salto; em outras redes, 0,0001 da moeda nativa.

### P: E se eu perder a frase de recuperação?

**R:** A operação pode travar no meio e o dinheiro pode ficar preso nos endereços intermediários. Guarde offline logo depois de gerar; não deixe só no navegador.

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

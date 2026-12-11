---
description: "Ver os bloqueios de token e de LP criados pela carteira: desbloquear, estender o prazo e adicionar quantidade."
---

# Meus bloqueios: desbloquear, estender e adicionar

Todo bloqueio de token e de LP criado com a plataforma vai para “Meus bloqueios”. A página reúne, por carteira, todos os seus registros, e quantidade bloqueada, quantidade já desbloqueada, data de desbloqueio e status são lidos direto do contrato on-chain.

## Antes de começar

1. Uma carteira EVM ([tutorial de instalação da MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
2. A mesma carteira que criou o bloqueio, na rede correspondente.
3. Os registros são contados por carteira e por rede: com outra carteira ou outra rede, eles não aparecem.

## Passo a passo

### 1. Abra a página e conecte a carteira

Abra [https://www.gtokentool.com/lockrecords?chainId=56](https://www.gtokentool.com/lockrecords?chainId=56), conecte a carteira que criou o bloqueio e escolha a rede correspondente.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Meus bloqueios: bloqueios de token e de LP na mesma lista</p></figcaption></figure>

A lista traz bloqueios de token e de LP juntos, com número do registro, tipo, endereço do token ou do LP, nome do bloqueio, quantidade bloqueada, quantidade já desbloqueada, data de desbloqueio e status.

Se a lista estiver vazia, confirme primeiro se você conectou a carteira que criou o bloqueio e se a rede no canto superior direito está certa.

### 2. Busque um registro

Digite o endereço completo do token ou do LP na caixa de busca e clique em `Buscar` para ver só os bloqueios daquele token ou LP. Clique em `Voltar para todos` para recuperar a lista completa.

### 3. Desbloqueie

Quando a data de desbloqueio chega, o status do registro fica disponível para desbloqueio. Clique em `Desbloquear` na linha e confirme a transação na carteira; os tokens ou o LP bloqueados voltam para a carteira conectada.

Antes do vencimento não existe entrada de desbloqueio, e o contrato não permite desbloquear antecipadamente.

### 4. Estenda o prazo

<figure><img src="../.gitbook/assets/en-lock-records-extend.png" alt=""><figcaption><p>Depois de clicar em “Aumentar o prazo do bloqueio”, informe uma data mais adiante</p></figcaption></figure>

À direita do registro, clique em `Aumentar o prazo do bloqueio` e escolha uma data posterior à atual. A quantidade bloqueada não muda: só a data de desbloqueio vai para frente.

### 5. Adicione quantidade ao bloqueio

À direita do registro, clique em `Adicionar ao bloqueio` e informe a nova quantidade total. A diferença precisa ser aprovada antes de entrar no bloqueio. A data de desbloqueio não muda, só a quantidade aumenta.

O contrato só aumenta a quantidade bloqueada, nunca diminui; um valor menor que o atual é recusado.

## Resultado e cuidados

* Ao desbloquear um bloqueio de token, os tokens voltam para a carteira e podem ser transferidos ou negociados normalmente.
* Ao desbloquear um bloqueio de LP, você recebe tokens LP; para retirar o pool é preciso ir à DEX correspondente.
* Estender o prazo e adicionar quantidade só andam para frente: não há desbloqueio antecipado nem redução da quantidade.
* Cada passo custa Gas; o status e as quantidades dos registros vêm sempre da leitura do contrato on-chain.

## Perguntas frequentes

### P: Por que os meus tokens bloqueados não aparecem na lista?

**R:** Confirme se a carteira conectada é a que criou o bloqueio e se a rede está correta. Os registros são contados por carteira e por rede: com outra carteira ou outra rede, eles não aparecem.

### P: Dá para desbloquear antes do prazo?

**R:** Não. A data de desbloqueio está gravada no contrato de lock, e antes dela não há como retirar.

### P: Dá para vender logo depois de desbloquear?

**R:** Com o bloqueio de token desbloqueado, os tokens voltam para a carteira e podem ser transferidos ou negociados normalmente; com o bloqueio de LP, você recebe tokens LP, e retirar o pool exige ir à DEX correspondente.

### P: Posso reduzir a quantidade bloqueada?

**R:** Não. O contrato de lock só permite adicionar, nunca reduzir; estender o prazo também só vale para uma data mais adiante.

### P: Como mostro à comunidade que a liquidez está travada?

**R:** Envie à comunidade o endereço do contrato de lock ou o hash da transação: a data de desbloqueio e a quantidade bloqueada podem ser conferidas publicamente no explorador de blocos.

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

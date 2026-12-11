---
description: Compre na curva de bonding da pump.fun, dispare a migração para o PumpSwap e continue comprando no pool novo, tudo no mesmo Jito Bundle.
---

# Migrar e comprar Pump

«Pump: migrar e comprar» compra na curva de bonding da pump.fun já concluída, dispara a migração para o PumpSwap e continua comprando no pool novo dentro do mesmo Jito Bundle. A curva interna e o pool externo usam duas tabelas de carteiras separadas. A faixa amarela informa o limite de endereços e quem paga. Sem conexão, a ação principal é **Connect**, e os botões «simular resultado» e «compra em bundle» não aparecem (esses textos estão na faixa amarela e no guia). A taxa no rodapé é **0.005 SOL** (valor unitário); o guia diz que a taxa de serviço é contada sobre todas as carteiras e quitada de uma vez pela primeira carteira do pool externo. O formulário vazio não tem seletor de DEX / PumpFun.

## Preparação

1. Um computador ou celular com uma carteira Solana instalada ([Instalar carteira Phantom](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. O contrato do token que já está na curva de bonding e pronto para migrar.
3. As carteiras de compra da curva interna e do pool externo, com o valor de compra de cada uma; a primeira carteira do pool externo precisa poder pagar a gorjeta do Jito e a taxa de serviço, além de assinar o disparo da migração.
4. **Custos e limites**:
   * Texto da faixa amarela: até **12** carteiras na curva interna; o limite do pool externo cai conforme o número de carteiras internas (com 1–4 / 5–8 / 9–12 internas, o externo fica em **6 / 4 / 2**). A gorjeta do Jito e a taxa de serviço de **0.005 SOL por carteira** saem da **primeira carteira do pool externo**; cada carteira ainda precisa do próprio valor de compra e da taxa de rede.
   * Texto do guia: taxa de serviço de **0.005 SOL × total de carteiras (internas + externas, VIP 0.001)**, quitada de uma vez pela primeira carteira do pool externo na transação de migração; a Fee no rodapé é o valor unitário.
   * Faixas de gorjeta de **0.0001 / 0.0003 / 0.0008** SOL.

## Passo a passo

### 1. Abra a página «Pump: migrar e comprar»

Acesse: [https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy)

O título da página é «Pump: migrar e comprar». Sem conexão, aparece **Connect**.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/q6ESS53AShMsxehPNxs6/pump-migrate-01-full.png" alt="Página inteira de migrar e comprar, sem carteira conectada"><figcaption><p>Tela completa sem conexão: token da compra, carteiras internas e externas, gorjeta de aceleração e a faixa amarela; a ação principal é Connect</p></figcaption></figure>

### 2. Informe o token da compra

Em «01 Token da compra», preencha o endereço do token. O formulário vazio desta página não tem seletor de DEX / PumpFun (a ferramenta é voltada à Pump).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SOC15a3nKVHsGhVXB84q/pump-migrate-02-token-dex.png" alt="Campo do token da compra vazio"><figcaption><p>Preencha o token que será migrado e comprado; não há lista de DEX</p></figcaption></figure>

### 3. Configure as carteiras da curva interna

Em «02 Configuração das carteiras da curva interna», clique em «Importar carteiras» e preencha as quantidades. Estado vazio: nenhuma carteira importada; clique em «Importar carteiras» para adicionar. Também há atualizar, excluir todas, transferir e consolidar.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KK5qDgU7d32iCCQTSHF6/pump-migrate-03-inner-empty.png" alt="Tabela de carteiras internas vazia"><figcaption><p>Com a lista interna vazia, importe as carteiras e preencha as quantidades; o limite está na faixa amarela</p></figcaption></figure>

### 4. Configure as carteiras do pool externo

Em «03 Configuração das carteiras do pool externo», importe as carteiras e preencha as quantidades. A primeira carteira do pool externo paga a taxa de serviço e a gorjeta do Jito e assina o disparo da migração.

{% hint style="warning" %}
Garanta SOL suficiente na primeira carteira do pool externo. Importe chaves privadas apenas na página oficial e não as envie para ninguém.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/bR9piXaiQ3FrEayj6A89/pump-migrate-04-outer-empty.png" alt="Tabela de carteiras externas vazia"><figcaption><p>Lista de carteiras externas; a primeira delas assume a taxa de serviço, a gorjeta e o disparo da migração</p></figcaption></figure>

### 5. Leia a faixa amarela e defina a gorjeta

Em «04 Gorjeta de aceleração», escolha a faixa. Leia a faixa amarela inteira (pontos principais do texto original): as compras na curva interna, a migração e as compras no pool externo são assinadas no mesmo Jito Bundle, executadas nessa ordem, e o pacote inteiro entra on-chain ou falha junto; até 12 carteiras internas; o externo fica em 6/4/2 conforme o número de internas; a gorjeta do Jito e a taxa de serviço de 0.005 SOL por carteira saem da primeira carteira do pool externo; «simular resultado» faz apenas a simulação do pacote inteiro, sem transmitir transações.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/x2DxS1SRfSJoWYHV1CYT/pump-migrate-05-tip.png" alt="Gorjeta de aceleração e a explicação em amarelo"><figcaption><p>Faixas de gorjeta e a explicação em amarelo sobre limite de endereços e quem paga</p></figcaption></figure>

### 6. Depois de conectar, simule e compre em bundle

Sem conexão, a ação principal do formulário é o **Connect** ainda não clicado, e os botões «simular resultado» e «compra em bundle» não aparecem. O «Como fazer» do guia diz: clique primeiro em «simular resultado» para simular o pacote inteiro na mainnet (sem transmitir) e, depois de conferir, clique em «compra em bundle». Conecte a carteira, use os botões que aparecerem na tela e confirme na carteira. A taxa no rodapé é **0.005 SOL** (valor unitário).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/WUJEkgLq9MaV8PWBqzL9/pump-migrate-06-actions.png" alt="Connect e taxa enquanto não há conexão"><figcaption><p>Sem conexão aparecem apenas Connect e a taxa de 0.005 SOL; os botões de simulação e de compra em bundle aparecem depois de conectar</p></figcaption></figure>

## Resultado e cuidados

* Compra na curva interna → migração → compra no pool externo vão no mesmo bundle: tudo passa ou tudo falha.
* O limite de endereços e quem paga valem pelo que está na faixa amarela; a Fee do rodapé é o valor unitário, e o total segue a fórmula do guia.
* Sem conexão, os botões «simular resultado» e «compra em bundle» não aparecem.
* Este tutorial não exibe resultados assinados nem enviados.

## Perguntas frequentes

### Q: Quantas carteiras cabem na curva interna e no pool externo?

**A:** Faixa amarela: até 12 na curva interna; no pool externo, 6 / 4 / 2 quando as internas são 1–4 / 5–8 / 9–12.

### Q: Quem paga a taxa de serviço e como ela é calculada?

**A:** Faixa amarela: a gorjeta do Jito e a taxa de serviço de 0.005 SOL por carteira saem da primeira carteira do pool externo. Guia: 0.005 SOL × total de carteiras (internas + externas, VIP 0.001), quitado de uma vez na transação de migração; a Fee do rodapé é o valor unitário.

### Q: Por que não vejo «simular resultado»?

**A:** Sem carteira conectada, o formulário mostra apenas Connect. Os textos de simulação e de compra em bundle estão na faixa amarela e no guia; depois de conectar, use os botões que a página mostrar.

### Q: Existe seletor de DEX?

**A:** O formulário vazio não tem seletor de DEX / PumpFun.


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

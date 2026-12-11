---
description: Gere endereços e chaves privadas Solana em lote no próprio navegador, com exportação para Excel e sem taxa de serviço.
---

# Gerar endereços Solana em lote

A ferramenta de **geração de carteiras em lote** do GTokenTool cria vários endereços e chaves privadas Solana localmente, no navegador: informe a quantidade, clique em “Gerar carteiras” e depois em “Exportar Excel”. Serve bem para montar uma matriz temporária de endereços ou distribuir um airdrop.

A taxa de serviço da plataforma é **nenhuma**. Tudo acontece na sua máquina, então a plataforma não tem acesso à seed phrase nem à chave privada.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=7WbdDzfv_20" %}

## Antes de começar

1. Basta um navegador no computador ou no celular (esta ferramenta **não precisa de carteira conectada**).
2. Exporte e faça backup logo depois de gerar; trate essas carteiras como temporárias e não guarde ativos principais nelas.
3. Rede **Solana Mainnet**. As capturas podem mostrar “Connect” sem conexão real; esta ferramenta não exige conexão.

## Passo a passo

### 1. Abra a página de geração em lote

Abra a página: [https://sol.gtokentool.com/zh-CN/walletManagement/batchCreateWallet](https://sol.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)

No canto superior direito, confirme o idioma e a rede **Solana Mainnet**. A página avisa que a geração das carteiras acontece no seu próprio computador.

<figure><img src="../../.gitbook/assets/01-batch-create-wallet-form.png" alt="Formulário de geração de carteiras em lote"><figcaption><p>Gerar endereços SOL em lote (quantidade / gerar / exportar Excel)</p></figcaption></figure>

### 2. Informe a quantidade e gere

Em “Quantidade”, digite quantas carteiras quer e clique em “Gerar carteiras”. A página lista os endereços e as chaves privadas (base58).

{% hint style="warning" %}
O resultado inclui chaves privadas. Não tire prints nem compartilhe, e não faça isso em dispositivos que você não confia. Exporte o backup assim que terminar.
{% endhint %}

### 3. Exporte para Excel e faça backup

Clique em “Exportar Excel” para salvar endereços e chaves privadas na máquina. Confirme que o arquivo abre normalmente antes de fechar a página.

{% hint style="info" %}
A chave privada e a geração rodam no front-end, no seu computador; a plataforma não guarda a sua chave. Trate as carteiras geradas como temporárias, para descartar depois do uso; se for usar por muito tempo, o backup é responsabilidade sua.
{% endhint %}

## Resultado e cuidados

* A página lista endereços e chaves privadas e o Excel abre para conferência: a geração terminou.
* Não há taxa de serviço; as operações on-chain seguintes continuam exigindo SOL para a tarifa de rede.
* Nunca use uma chave privada sem backup para guardar valores altos.

## Perguntas frequentes

### Q: As carteiras geradas vêm com chave privada? Como exporto?

**A:** Vêm. Cada carteira tem a chave privada correspondente; clique em “Exportar Excel” depois de gerar para salvar tudo.

### Q: A chave privada é enviada para a plataforma?

**A:** Não. A geração e o tratamento das chaves acontecem no seu navegador; a plataforma não envia nem guarda nada.

### Q: Posso usar essas carteiras para guardar ativos principais?

**A:** Não é recomendado. Use como carteiras temporárias; se for mantê-las, faça backup offline da chave/seed e confirme que o backup está completo.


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

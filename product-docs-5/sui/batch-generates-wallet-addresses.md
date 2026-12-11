---
description: "Gerar carteiras Sui em lote: endereços e chaves privadas criados no navegador, com exportação em Excel."
---

# Como criar carteiras Sui em lote

Criar várias carteiras Sui na mão dá muito trabalho, principalmente na hora de guardar as frases de recuperação. A ferramenta de criação em lote da GTokenTool pede apenas a quantidade: ela gera endereços e chaves privadas direto no navegador e exporta uma planilha Excel, fácil de importar no envio em lote ou em ferramentas de mercado.

Todo o processo roda no navegador, sem passar por servidor, e não tem custo.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de começar

1. Um computador confiável; de preferência, fique offline durante a geração.
2. Acesse [https://sui.gtokentool.com](https://sui.gtokentool.com/) no Chrome, Edge ou outro navegador comum.
3. A ferramenta não pede conexão de carteira nem gasta SUI.
4. Exporte o Excel e guarde as chaves privadas offline assim que gerar; se recarregar a página, as carteiras não exportadas se perdem.

## Passo a passo

### 1. Abra a página de criação em lote

Acesse: [https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet](https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-form.png" alt="Página de criação de carteiras em lote"><figcaption><p>Criação de carteiras em lote: informe a quantidade</p></figcaption></figure>

### 2. Informe a quantidade e gere as carteiras

Digite quantas carteiras quer e clique em «Gerar carteiras». O navegador cria endereços e chaves privadas localmente e os exibe na tabela abaixo.

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-generated.png" alt="Resultado da geração"><figcaption><p>Carteiras geradas: lista de endereços e chaves privadas</p></figcaption></figure>

### 3. Exporte o Excel e faça o backup

Clique em «Exportar Excel» para salvar endereços e chaves privadas no seu computador. Guarde offline, e não suba para drives na nuvem nem mande por apps de mensagem.

## Resultado e cuidados

* A criação em lote é um recurso gratuito, **sem nenhuma cobrança**.
* As chaves privadas servem só para gerar e depois importar; tudo roda no navegador e a plataforma não guarda nada.
* Trate as carteiras geradas como descartáveis; não guarde ativos principais nelas.
* Recarregar ou fechar a página apaga as carteiras não exportadas, então exporte o backup antes de qualquer coisa.
* Depois de importar no envio em lote, no bot de mercado e em outras ferramentas, faça um teste pequeno primeiro.

## Dúvidas frequentes

### P: As carteiras são geradas localmente?

**R:** Sim. Endereços e chaves privadas são criados pelo navegador, sem passar por servidor. Mesmo assim, prefira trabalhar offline e em um dispositivo confiável.

### P: Em que formato saem as chaves privadas?

**R:** A planilha traz duas colunas, endereço da carteira e chave privada em Base64, prontas para importar nas ferramentas em lote da plataforma.

### P: Gerar carteiras em lote é seguro?

**R:** A geração acontece localmente e a plataforma não guarda as chaves; o risco está no ambiente do dispositivo e no cuidado com as chaves. Use um dispositivo dedicado, exporte logo e guarde offline — nada de print ou de repassar a chave privada.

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

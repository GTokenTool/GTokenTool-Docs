---
description: "Sem conectar carteira: informe o endereço do token e veja autoridades, metadados, concentração de holders e pools de liquidez, com os pontos de risco marcados."
---

# Análise de segurança de contrato Solana

A ferramenta de análise de segurança lê as autoridades, a concentração de holders, os pools de liquidez e os dados básicos de um token Solana, e marca os pontos de risco. Ela serve como primeira triagem antes de comprar ou firmar parceria; as conclusões importantes ainda devem ser confirmadas on-chain ou nas fontes oficiais do projeto.

O recurso é gratuito e não exige conectar carteira. O resultado é apenas informativo e não constitui recomendação de investimento.

## Preparação

1. O endereço do contrato do token a analisar. Pegue nos canais oficiais do projeto e confirme que copiou certo antes de olhar o resultado.
2. Não precisa conectar carteira e não há cobrança.

## Passo a passo

### 1. Abra a página de análise e confirme a rede

Nas ferramentas Solana do GTokenTool, abra «Análise de segurança do contrato» (“Risco de segurança do contrato”, no menu de gestão de tokens à direita). Confirme que a rede no canto superior direito é **Solana Mainnet**. O recurso funciona sem carteira conectada.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-page.png" alt=""><figcaption><p>Confirmar a rede</p></figcaption></figure>

### 2. Informe o endereço do token e clique em “Analisar”

Cole o endereço do contrato em “Endereço do token” e clique em “Analisar”.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-analyze.png" alt=""><figcaption><p>Informar o token e clicar em analisar</p></figcaption></figure>

### 3. Veja as informações básicas e a análise de risco

Quando a análise termina, a página mostra, nesta ordem:

**Informações básicas**: nome, símbolo, endereço do contrato, oferta total, blockchain, decimais, modo do token (por exemplo, SPL Token 2022), endereço do criador e descrição. Comece conferindo se nome, símbolo, oferta, decimais e tipo de programa batem com as informações oficiais. Ícone igual não é prova de que é o mesmo token.

**Análise de risco**: no canto superior direito há o total de itens “seguros” e “com risco”, e abaixo vem o resultado de cada verificação, marcado como “seguro” ou “com risco”:

* **Código aberto do contrato**: o programa do token está publicado on-chain e não pode ser alterado depois da emissão.
* **Autoridade de mintagem**: enquanto a autoridade estiver ativa, o criador pode mintar tokens a qualquer momento.
* **Autoridade de congelamento**: enquanto a autoridade estiver ativa, o criador pode congelar a conta de qualquer holder.
* **Metadados alteráveis**: enquanto os metadados puderem ser alterados, nome, símbolo ou ícone podem mudar depois.
* **Concentração do Top 10**: a fatia somada dos 10 maiores holders. Quanto maior, mais concentrado o token, e mais fácil uma venda grande derrubar o preço.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-risk.png" alt=""><figcaption><p>Informações básicas e análise de risco</p></figcaption></figure>

### 4. Veja os pools de liquidez e a distribuição de holders

Continue descendo:

**Pools de liquidez**: lista os pools do token e os valores. Se não houver pool, aparece “sem dados”.

**Distribuição de holders**: mostra o número de endereços, a fatia do Top 10 e, para os 10 maiores, posição, endereço, percentual e quantidade.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-holders.png" alt=""><figcaption><p>Pools de liquidez e distribuição de holders</p></figcaption></figure>

## Como ler o resultado

* Enquanto as autoridades de mintagem, congelamento e metadados estiverem ativas, os holders ainda podem ver a oferta mudar, contas serem congeladas ou metadados editados. A página também avisa: tokens que permitem mintar e alterar alíquotas são mais arriscados — se a taxa de venda for mudada para 99%, o token vira um “pote fechado” impossível de vender, e a mintagem pode causar o mesmo efeito.
* Quanto maior a fatia do Top 10, mais concentrado o token e maior o impacto de uma venda grande no preço.
* A ferramenta faz só a primeira triagem; o resultado é informativo e não é recomendação de investimento. Confirme as conclusões no explorador de blocos ou nas fontes oficiais do projeto.

## Perguntas frequentes

### Q: Preciso conectar carteira para usar a análise?

**A:** Não. Basta informar o endereço do token.

### Q: A análise é cobrada?

**A:** Não; a página mostra a taxa de serviço como “grátis”.

### Q: Se o resultado disser “seguro”, posso comprar tranquilo?

**A:** Não. O resultado serve só como primeira triagem de risco e não é recomendação de investimento; confirme as conclusões on-chain ou nas fontes oficiais.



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

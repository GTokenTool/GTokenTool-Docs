---
description: "Criar site oficial: preencha os dados do projeto, escolha o template, deixe a copy ser gerada e publique depois da checagem."
---

# Criar site oficial

Na página [Criar site oficial](https://www.gtokentool.com/site/new?chainId=56) você preenche os dados do projeto à esquerda e vê o preview em tempo real à direita. Informando o endereço do contrato, a página lê sozinha nome, símbolo e casas decimais do token; a copy vem gerada de primeira, e quando estiver do seu jeito e a checagem toda verde, clique em publicar para receber o site em `{prefixo}.gtokensite.com`.

Hoje a publicação é gratuita; domínio personalizado você compra e configura a resolução por conta própria.

## Antes de começar

1. Uma carteira no navegador: MetaMask ou qualquer carteira EVM. O site pertence ao endereço da carteira, e salvar rascunho, publicar e excluir exigem assinatura; carteira em modo observação não assina.
2. Dados do projeto: nome (até 6 caracteres) e uma frase de apresentação; se você deixar a apresentação em branco, um texto é gerado a partir dos dados on-chain.
3. Endereço do contrato (opcional): informando, a página lê nome, símbolo e casas decimais; sem ele também dá para criar o site, só não aparecem dados do token.
4. Prefixo do domínio: só letras, números e hífen, e vale quem chega primeiro; o endereço padrão é `{prefixo}.gtokensite.com`. O domínio personalizado é comprado por você, com um CNAME no DNS: host `www` e valor `sites.gtokentool.com`.
5. Template e tema: 3 templates (Coral Chain, Cartoon Token, Field Journal), cada um com 3 temas; o logo é opcional e, sem ele, a página usa um quadrado com as iniciais do projeto.

## Passo a passo

### 1. Conecte a carteira

Abra a página de publicação e conecte a carteira; quando o endereço aparece no canto superior direito, a “carteira proprietária” mostra esse endereço, e todas as gravações e publicações passam a ser assinadas por ela.

<figure><img src="../../.gitbook/assets/site-form-2026-12.png" alt=""><figcaption><p>À esquerda você preenche, à direita o preview em tempo real</p></figcaption></figure>

### 2. Preencha os dados do projeto

Preencha em ordem o nome do projeto, o endereço do contrato (opcional), a rede, o tipo de projeto e a frase de apresentação; depois informe o prefixo do domínio ou clique em “preencher com o nome do projeto”, e envie o logo se quiser.

### 3. Escolha template e tema

Em “template”, clique em um dos modelos e, em “tema”, escolha a paleta. A lista de checagem à direita verifica na hora template, copy, nome do projeto, conformidade e SEO.

<figure><img src="../../.gitbook/assets/site-templates-2026-12.png" alt=""><figcaption><p>3 templates e 3 temas, troca com um clique</p></figcaption></figure>

### 4. Ajuste copy, SEO e contato

“Copy”, “SEO” e “contato” já vêm gerados e podem ser editados ao abrir; o contato pode ficar em branco e ainda assim o site publica, e, se preenchido, aparece no rodapé. A checagem de conformidade barra palavras de risco, como promessa de rendimento.

### 5. Informe o domínio e publique

Em “publicação”, confirme o prefixo do subdomínio; se quiser usar domínio próprio, informe o domínio personalizado e adicione o CNAME no registrador conforme a indicação.

Clique em “publicar site” (ou antes em “salvar rascunho”) e assine na carteira. Só publique com a checagem toda verde; depois de publicar, o endereço é `{prefixo}.gtokensite.com`.

<figure><img src="../../.gitbook/assets/site-publish-2026-12.png" alt=""><figcaption><p>Subdomínio, domínio personalizado e o botão de publicar</p></figcaption></figure>

## Resultado e cuidados

* O endereço padrão é `{prefixo}.gtokensite.com`; o domínio personalizado só funciona depois que o DNS propaga, normalmente em 10 minutos e, em domínio recém-registrado, até cerca de 1 hora.
* Se você alterar o rascunho e publicar de novo, o site no ar é atualizado a partir do mesmo projeto, sem precisar criar outro.
* O site pertence à carteira: trocando de carteira você não vê os sites dos outros, e excluir também exige assinatura.
* A publicação em si é gratuita; domínio personalizado e renovação ficam por sua conta.
* Não escreva promessa de rendimento nem “capital garantido” na copy: a checagem de conformidade barra.

## Perguntas frequentes

### P: Preciso saber programar uma página web?

**R:** Não. Escolha o template, preencha os dados do projeto e a página é gerada; a copy você ajusta como quiser.

### P: De onde vêm os dados da página?

**R:** Nome, símbolo, total emitido e endereço do contrato vêm da chain, então a página nunca fica diferente do contrato.

### P: Os buscadores indexam a página?

**R:** Indexam. A página entrega HTML de verdade, com metadados próprios, e antes de publicar passa pela checagem de SEO.

### P: Dá para alterar depois de publicar?

**R:** Dá. Altere o rascunho e publique de novo: o site no ar é atualizado a partir do mesmo projeto.

### P: Como configuro um domínio personalizado?

**R:** Compre o domínio e adicione um CNAME no DNS: host `www` e valor `sites.gtokentool.com`. O site só abre nesse domínio depois que a resolução propaga.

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

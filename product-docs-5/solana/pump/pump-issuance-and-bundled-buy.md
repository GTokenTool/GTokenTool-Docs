---
description: Crie o token na Pump.fun e coloque a primeira compra da carteira criadora e as compras das carteiras importadas no mesmo Jito Bundle.
---

# Lançar PUMP e comprar em bundle

Ao abrir «Pump: lançar e comprar», você preenche os dados do token, envia o logo e faz a primeira compra da carteira criadora — além, se quiser, das compras de várias carteiras importadas — dentro do mesmo Jito Bundle que cria o token na pump.fun. O pacote inteiro executa de forma atômica: ou tudo passa, ou tudo falha. Sem carteira conectada, o botão de ação no rodapé aparece como **Connect**; só depois de conectar surgem «Criar agora» e as faixas de gorjeta.

## Tutorial em vídeo

{% embed url="https://youtu.be/RXyiSEgt90o" %}

## Preparação

1. Uma carteira Solana ([Instalar carteira Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)). Confirme que a rede na barra do topo é **Solana Mainnet**.
2. SOL suficiente na carteira criadora para: a primeira compra do campo «Quantidade da compra», a taxa de serviço da plataforma, a gorjeta do Jito (definida depois de conectar), a taxa de rede e, opcionalmente, a «geração antecipada do contrato do token» (0.08 SOL).
3. Nome, símbolo, descrição e logo do token (recomendado 256×256, png / jpg / jpeg / gif).
4. Se ativar «Importar carteiras secundárias para comprar primeiro», tenha em mãos as carteiras importadas e o valor de compra de cada uma; nunca cole chaves privadas em chats ou documentos.
5. **Custos (valem os que a página mostrar no momento)**: a área de lançamento informa **0.02 SOL por endereço**, pagos pela carteira criadora. O guia da mesma página ainda diz: VIP 0.001; com «lançar e migrar comprando» ativado, passa a 0.1 SOL fixo. O «limite por operação» do guia diz que a Pump aceita até 16 endereços importados e a LetsBonk 12, enquanto o formulário de lançamento diz «até 12 endereços» — quando as duas versões divergirem, vale o que a sua tela mostra no momento da operação.

## Passo a passo

### 1. Abra a página «Pump: lançar e comprar»

Acesse: [https://sol.gtokentool.com/zh-CN/pump/bundle](https://sol.gtokentool.com/zh-CN/pump/bundle)

O título da página é «Pump: lançar e comprar». Clique em **Connect** no canto superior direito para conectar a carteira e confirme que a rede é **Solana Mainnet**. O seletor de idioma, no topo, permite trocar o idioma da interface.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-01-full-unconnected.png" alt="Página inteira de Pump: lançar e comprar, sem carteira conectada"><figcaption><p>Tela completa sem conexão: dados do token, ícone, opções de recursos, parâmetros de compra de outras carteiras, contrato do token e área de lançamento; o botão de lançamento é Connect</p></figcaption></figure>

### 2. Preencha os dados do token e escolha a moeda de captação

Em «Dados do token», preencha:

* **Nome do token**
* **Símbolo do token**
* **Quantidade da compra (SOL)**: é o valor da primeira compra da carteira criadora na transação de lançamento. A página explica: na pump, todos os tokens vão para a liquidez e você pode comprar uma parte antes; garanta que a carteira criadora tenha saldo para isso.
* **Descrição**
* **Moeda de captação**: SOL ou USDC

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-02-token-fields.png" alt="Campos de dados do token"><figcaption><p>Preencha nome, símbolo e quantidade da compra, e escolha SOL ou USDC como moeda de captação</p></figcaption></figure>

### 3. Envie o ícone do token

Em «Ícone do token», arraste ou clique para enviar o logo. O tamanho recomendado é 256×256 pixels; aceita png, jpg, jpeg e gif. Se o upload não funcionar, tente trocar de rede.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-03-logo-upload.png" alt="Área de upload do ícone ainda vazia"><figcaption><p>Área do ícone: arraste ou clique para enviar, 256×256 recomendado</p></figcaption></figure>

### 4. Ative as opções de recursos conforme a necessidade

Em «Opções de recursos» há chaves que vêm desligadas por padrão:

* **Adicionar contatos (opcional)**
* **Modo caótico**
* **Recompensas para holders**
* **Lançar e migrar comprando**

Na primeira vez, deixe as três últimas desligadas até entender os custos e os requisitos da primeira compra. Ao ativar «Adicionar contatos», aparecem os campos de site, Telegram, Twitter etc.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-04-options.png" alt="Opções de recursos todas desligadas"><figcaption><p>Opções de recursos: adicionar contatos, modo caótico, recompensas para holders e lançar e migrar comprando</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-07-contacts-empty.png" alt="Campos de contato vazios depois de abrir a opção"><figcaption><p>Com «Adicionar contatos» aberto, preencha site, Telegram e Twitter (opcional)</p></figcaption></figure>

### 5. (Opcional) Importe carteiras secundárias para comprar primeiro

Em «Parâmetros de compra de outras carteiras», ative «Importar carteiras secundárias para comprar primeiro» e siga as instruções da página para adicionar as carteiras e o valor de compra de cada uma. A taxa de serviço é paga pela carteira criadora.

{% hint style="warning" %}
As chaves privadas importadas são usadas apenas para assinar localmente no navegador. Não envie chaves privadas para ninguém e não as exponha em capturas de tela ou conversas. Em cada carteira importada, deixe folga de saldo para a taxa de rede — não use o saldo inteiro na compra.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-05-import-wallets-off.png" alt="Chave de importação de carteiras desligada"><figcaption><p>Área de parâmetros com «Importar carteiras secundárias para comprar primeiro» desligada; ative e importe quando precisar</p></figcaption></figure>

### 6. Confira custos e a opção de contrato e crie depois de conectar

Em «Contrato do token» há a opção «Gerar o contrato do token antecipadamente (0.08 SOL)». A área de lançamento informa: até 12 endereços, com todas as taxas de serviço pagas pela carteira criadora, a 0.02 SOL por endereço.

Sem conexão, o botão de lançamento é **Connect**. Depois de conectar, escolha a faixa de gorjeta seguindo o «Como fazer» da página (exemplos do guia: 0.0001 / 0.0003 / 0.0008 ou valor personalizado), revise toda a configuração e clique em «Criar agora», confirmando a assinatura na carteira. O aviso de resultado mostra o endereço do contrato e outras informações (este tutorial não exibe captura de resultado assinado).

O limite de endereços no guia da mesma página pode divergir do «até 12 endereços» do formulário — vale o texto que a página mostrar antes de você enviar.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-06-tip-and-fee.png" alt="Custos da área de lançamento e o guia da página"><figcaption><p>Explicação dos custos na área de lançamento e o limite de endereços e a taxa de serviço no guia «Como comprar em bundle na pump.fun» da mesma página</p></figcaption></figure>

## Resultado e cuidados

* A criação e as compras são enviadas como um único Jito Bundle: o pacote inteiro passa ou falha. O guia diz que, se não for on-chain, não há cobrança de criação, compras, taxa de serviço nem gorjeta.
* Guarde o endereço do contrato que aparece no resultado e confira na Solscan ou na Pump.fun.
* Metadados renunciados ou fixados (nome, símbolo etc.) são difíceis de alterar depois da criação; revise antes de enviar.
* «Modo caótico», «Recompensas para holders» e «Lançar e migrar comprando» mudam os custos e os requisitos da primeira compra; leia a explicação da página antes de ativar.

## Perguntas frequentes

### Q: As outras carteiras compram ao mesmo tempo?

**A:** Sim. A criação do token, a primeira compra da carteira criadora, a taxa de serviço e a gorjeta vão no mesmo bundle; os grupos de ordens das carteiras importadas vêm logo em seguida. A página explica que o bundle é enviado a vários block engines do Jito ao mesmo tempo.

### Q: Quantos endereços cabem em um lançamento?

**A:** O formulário de lançamento diz «até 12 endereços». O guia da mesma página diz até 16 endereços importados na Pump e 12 na LetsBonk. Vale o que a página mostrar no momento da operação — não passe do limite que você vê.

### Q: Como a taxa de serviço é calculada e quem paga?

**A:** A área de lançamento mostra 0.02 SOL por endereço, pagos pela carteira criadora. O FAQ da mesma página ainda cita VIP 0.001; com «lançar e migrar comprando» ativado, o valor passa a 0.1 SOL fixo; gerar o contrato antecipadamente custa mais 0.08 SOL.

### Q: O que é a «Quantidade da compra» na criação?

**A:** É o valor da primeira compra da carteira criadora. O saldo dela precisa cobrir a compra, a taxa de serviço, a gorjeta do Jito e a taxa de rede.

### Q: Se o pacote falhar, há cobrança?

**A:** Segundo o guia da página, o bundle é atômico: se nada for on-chain, não há cobrança de criação, compras, taxa de serviço nem gorjeta.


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

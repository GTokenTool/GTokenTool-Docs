---
description: Consultar informações do token, transferir, mintar mais, queimar, atualizar metadados e renunciar à propriedade.
---

# Gerenciar token TON (consultar, transferir, mintar, queimar, renunciar à propriedade)

A página de gerenciamento lista os Jettons que a carteira possui ou administra; ao abrir um token, você vê saldo, suprimento total, administrador e metadados. A página de detalhes também oferece transferência, mintagem extra, queima, atualização de metadados e renúncia à propriedade; mintagem extra e renúncia custam 2 TON de taxa cada, com o Gas à parte.

## Antes de começar

1. Uma carteira Tonkeeper ([como instalar a Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. A carteira que possui ou administra o token; para apenas consultar informações, não é preciso conectar.
3. O nome, o símbolo ou o endereço do contrato principal do Jetton.
4. Mintagem extra e renúncia custam 2 TON de taxa cada; transferir, queimar e atualizar metadados exigem apenas o Gas da rede, conforme a confirmação da carteira.

## Passo a passo

### 1. Abra o gerenciamento e conecte a carteira

Abra: [https://ton.gtokentool.com/management](https://ton.gtokentool.com/management)

Clique em «Conectar carteira» no canto superior direito, escolha a Tonkeeper e confirme. Depois da conexão, a página lista os Jettons que a carteira possui ou administra.

<figure><img src="../.gitbook/assets/ton-manage-list-2026-12.png" alt="Lista de tokens gerenciados"><figcaption><p>Gerenciar token: lista, busca e abertura do token</p></figcaption></figure>

### 2. Encontre o token

* **Pela lista:** com a carteira conectada, localize o token em «Lista de tokens» por nome, símbolo ou saldo e clique para abrir os detalhes.
* **Pelo endereço:** cole o endereço do contrato principal do Jetton na busca e clique em «Abrir». Dá para consultar as informações sem conectar a carteira.

### 3. Consulte as informações do token

A página de detalhes mostra nome, símbolo, suprimento total, número de holders, decimais, endereço do administrador e o status dos metadados. Se você for o administrador, também vê as entradas «Mintar mais», «Editar token» e «Renunciar à propriedade»; o cartão «Minha carteira», à direita, permite transferir direto.

<figure><img src="../.gitbook/assets/ton-manage-token-2026-12.png" alt="Página de detalhes do token"><figcaption><p>Em destaque: mintar mais, editar token e renunciar à propriedade</p></figcaption></figure>

### 4. Transferir

No cartão «Minha carteira», à direita, preencha:

* **Endereço da carteira de destino:** endereços TON existem em vários formatos, então confira o endereço completo;
* **Valor:** respeitando os decimais do token; a página mostra o saldo disponível.

Clique em «Transferir» e confirme a transação na Tonkeeper. A transferência cobra apenas o Gas da rede, sem taxa extra da plataforma.

<figure><img src="../.gitbook/assets/ton-manage-transfer-2026-12.png" alt="Transferência de token"><figcaption><p>Em destaque: endereço de destino e valor; clique em «Transferir» para confirmar</p></figcaption></figure>

### 5. Operações de administrador

A página de detalhes mostra as entradas conforme a permissão da carteira atual. Se você não for administrador, mintar mais, editar token e renunciar à propriedade não aparecem.

#### Mintar mais

Clique em «Mintar mais» no topo, informe a quantidade adicional e a página avisa sobre a taxa de 2 TON, com o Gas à parte. Clique em «Enviar» e confirme na carteira: o suprimento total aumenta.

<figure><img src="../.gitbook/assets/ton-manage-mint-2026-12.png" alt="Mintagem extra de tokens"><figcaption><p>Mintar mais: informe a quantidade; taxa de 2 TON</p></figcaption></figure>

#### Atualizar metadados

Clique em «Editar token» para trocar o logo e mudar nome completo, símbolo e descrição. Confira tudo, clique em «Salvar» e confirme a transação na carteira.

<figure><img src="../.gitbook/assets/ton-manage-edit-2026-12.png" alt="Edição do token"><figcaption><p>Editar token: trocar logo e mudar nome, símbolo e descrição</p></figcaption></figure>

#### Renunciar à propriedade

Clique em «Renunciar à propriedade», ao lado do endereço do administrador; a janela lista o que você não poderá mais fazer depois: trocar o logo, mintar mais e mudar nome e descrição. Confirme em «Renunciar»: taxa de 2 TON, Gas à parte e operação sem volta.

<figure><img src="../.gitbook/assets/ton-manage-revoke-2026-12.png" alt="Renúncia à propriedade"><figcaption><p>Renunciar à propriedade: sem reversão depois da confirmação</p></figcaption></figure>

#### Queimar

A queima reduz o suprimento e cobra apenas o Gas da rede; confira quantidade e contrato do token antes de assinar.

## Resultado e cuidados

* Depois de uma transferência ou operação, a página de detalhes atualiza saldo, suprimento e status do administrador, e dá para conferir a transação no explorador da TON.
* Mintagem extra e renúncia custam 2 TON de taxa cada; as demais operações cobram apenas o Gas da rede, conforme a confirmação da carteira.
* Depois da renúncia, o administrador passa a exibir «Propriedade renunciada» e não há mais como mintar, mudar informações ou recuperar a permissão.
* Transferência, queima e renúncia não têm volta: confira endereço, quantidade e contrato antes de assinar.

## Dúvidas frequentes

### P: Não vejo na página o token que criei.

**R:** Confirme que a carteira conectada é a que criou ou detém o token. Você também pode colar o endereço do contrato principal do Jetton e clicar em «Abrir».

### P: Quanto custam a mintagem extra e a renúncia?

**R:** 2 TON de taxa da plataforma cada, mais o Gas da rede, conforme o valor exibido na confirmação da carteira.

### P: Dá para mudar as informações do token depois de renunciar?

**R:** Não. A renúncia não tem volta e, depois dela, não há como mintar nem mudar nome, símbolo, descrição e logo.

### P: A transferência cobra taxa da plataforma?

**R:** Não, apenas o Gas da rede. Confira o endereço e a quantidade e confirme na carteira.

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

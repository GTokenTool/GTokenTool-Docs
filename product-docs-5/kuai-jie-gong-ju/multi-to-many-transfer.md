---
description: "Ferramenta de envio em lote na EVM em que cada carteira de origem envia para um endereço de destino: pares assinados localmente e enviados um a um."
---

# Transferência muitos-para-muitos

Na transferência muitos-para-muitos não é uma carteira mandando para a lista inteira: é “a primeira carteira de origem envia para o primeiro endereço, a segunda para o segundo”, pareado por linha. Cada par é assinado e enviado pela própria carteira de origem; você pode usar o mesmo valor para todos ou definir valor e ritmo par por par. Serve para esvaziar o saldo de várias carteiras conforme uma lista.

## Antes de começar

1. A página da transferência muitos-para-muitos: [https://www.gtokentool.com/sendertoken/many-to?chainId=56-many?chainId=56](https://www.gtokentool.com/sendertoken/many-to?chainId=56-many?chainId=56).
2. As chaves privadas das carteiras de origem, uma por linha. Em cada carteira, deixe “valor a enviar + taxa de serviço + Gas”.
3. Os endereços de destino, um por linha, na mesma quantidade das chaves privadas: a primeira chave privada corresponde ao primeiro endereço.
4. Para enviar token, tenha o endereço do contrato ERC-20 / BEP-20; com o campo de token em branco, o envio é da moeda nativa da rede.
5. Esta ferramenta não precisa de carteira do navegador: a assinatura usa as chaves privadas que você informa.
6. A taxa é cobrada por par de carteiras. Na BNB Chain a página mostra 0,0005 BNB por par; em outra rede, a cobrança é na moeda nativa daquela rede, conforme a linha de taxa no rodapé.

## Passo a passo

### 1. Informe as chaves privadas de origem e os endereços de destino

Abra a página e confirme se a rede no canto superior direito é a BNB Chain (você também pode entrar direto com `?chainId=56`). Com o campo de token em branco, o envio é de BNB; com o endereço do contrato preenchido, é do token correspondente.

À esquerda, em “Endereços de origem (chaves privadas)”, informe uma chave privada por linha; à direita, em “Endereços de destino”, informe um endereço por linha. As duas colunas são pareadas pela ordem das linhas. Com muitas carteiras, clique em “Enviar arquivo de pares”: o CSV traz um par “chave privada, endereço de destino” por linha, com valor opcional; se não souber o formato, clique em “Baixar modelo”.

Ao sair do campo, as duplicatas são removidas automaticamente e a página mostra “Carteiras de origem: N / Endereços de destino: N”; os dois números precisam bater para seguir.

<figure><img src="../.gitbook/assets/en-mm-step1-pairs.png" alt=""><figcaption><p>Preencha as chaves privadas e os endereços por linha e clique em “Avançar” (as chaves aparecem borradas na imagem)</p></figcaption></figure>

### 2. Escolha o modo de valor e o intervalo entre envios

Clique em “Avançar” para ir à página de confirmação. Os quatro números no topo dão o panorama: ativo, pares, total a transferir e Gas estimado.

* **Valor da transferência**: valor fixo, saldo total, manter um saldo fixo, aleatório dentro de uma faixa ou personalizado por linha. Com “saldo total”, a moeda nativa desconta antes a taxa de serviço e o Gas; com “personalizado por linha”, preencha a coluna “Quantidade” da tabela abaixo, linha por linha.
* **Intervalo entre envios**: sem intervalo, intervalo fixo ou intervalo aleatório. Sem intervalo, cada lote envia até 5 carteiras de origem em paralelo; com intervalo, cada envio espera a confirmação do anterior.

A tabela lista, par por par, “carteira de origem / saldo / endereço de destino / quantidade”. Nos pares em que o saldo não cobre transferência, taxa e Gas, a quantidade fica em vermelho e a página explica o motivo abaixo; o ícone de atualizar ao lado de “Saldo” relê os valores.

<figure><img src="../.gitbook/assets/en-mm-step2-confirm.png" alt=""><figcaption><p>Página de confirmação: modo de valor, intervalo e conferência par por par</p></figcaption></figure>

### 3. Confira a taxa e envie

No rodapé aparece a taxa da rede atual — por exemplo, na BNB Chain, “Taxa: 0,0005 BNB por par”, o que dá 0,0015 BNB para 3 pares. Confira e clique em “Enviar transações”.

No envio, a chave privada de cada carteira de origem assina localmente e a transação é transmitida na hora, sem precisar confirmar uma a uma na carteira do navegador. No meio do processo dá para clicar em “Parar”, que interrompe apenas os pares seguintes; pares que falharam podem ser repetidos individualmente, e o resultado pode ser exportado em CSV para conciliação.

<figure><img src="../.gitbook/assets/en-mm-fee.png" alt=""><figcaption><p>A taxa por par fica no rodapé; confira de novo antes de enviar</p></figcaption></figure>

## Resultado e cuidados

* Cada par primeiro transfere o ativo ao destinatário e depois paga a taxa de serviço em separado (quando a taxa da rede é 0, sobra só a transferência); o Gas das duas transações sai da carteira de origem.
* Se a taxa de serviço não for paga, os tokens já saíram. A tabela de resultados marca “taxa não enviada”: pague só essa parte, sem reenviar o par inteiro.
* A mesma carteira de origem não pode aparecer duas vezes: em paralelo, o nonce colide. Para uma carteira enviar a vários endereços, use o envio em lote comum.
* Enviar ERC-20 não exige aprovação (approve): o token vai direto da carteira de origem para o destinatário.
* A chave privada fica só na memória da aba atual, para assinar localmente: não é enviada e não é gravada no rascunho do formulário.
* Com “saldo total” na moeda nativa, a ferramenta reserva espaço para taxa e Gas, para a carteira não ficar sem conseguir enviar a transação.

## Perguntas frequentes

### P: Qual a diferença em relação ao envio em lote comum?

**R:** No envio em lote comum, uma carteira envia para muitos endereços; na transferência muitos-para-muitos, cada carteira de origem tem o seu único endereço de destino, e a origem de cada valor é diferente.

### P: A chave privada é enviada ou salva?

**R:** Não. Ela existe só na memória da aba atual, para assinar localmente: não vai para servidor nem para o rascunho do formulário.

### P: Para enviar USDT e outros tokens, preciso aprovar antes?

**R:** Não. O token vai direto da carteira de origem para o destinatário, sem pedido de aprovação; basta que cada carteira de origem tenha a moeda nativa da rede para taxa e Gas.

### P: Se um envio falhar no meio, afeta as outras carteiras?

**R:** Não. Os outros pares continuam; a tabela mostra sucesso, falha e não processado separadamente, e “Repetir” reenvia só os pares incompletos, sem duplicar os que já deram certo.

### P: Como a taxa de serviço é calculada?

**R:** Por par, sem desconto por volume: na BNB Chain, 0,0005 BNB por par de carteiras, mais o Gas das duas transações de cada par, pago pela carteira de origem.

### P: Quais redes são suportadas?

**R:** Todas as redes EVM que aparecem no menu de rede no canto superior direito: BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, X Layer e outras. A taxa de cada rede é cobrada na moeda nativa dela; depois de trocar de rede, vale a linha de taxa no rodapé.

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

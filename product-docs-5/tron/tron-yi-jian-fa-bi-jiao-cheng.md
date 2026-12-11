# Emissão de token TRC-20 em um clique na Tron

A ferramenta de emissão da GTokenTool na Tron cria tokens TRC-20 padrão ou TRC-20 com taxa: você preenche nome, símbolo, decimais, suprimento total e o endereço do administrador, assina com a carteira e o contrato vai para a rede — sem escrever código.

A taxa de implantação da plataforma é fixa em **500 TRX**. A energia necessária é alugada automaticamente pelo preço de mercado no momento em que você clica em criar, sem precisar de staking antecipado: um token padrão pede cerca de **720.000** de energia e um token com taxa, cerca de **950.000**; a página mostra o total estimado com a cotação do momento.

## Tutorial em vídeo

{% embed url="https://youtu.be/MRlMsS9LBxg" %}

## Antes de começar

1. TronLink ou qualquer carteira de navegador que injete o objeto da rede Tron.
2. TRX suficiente na carteira: 500 TRX da plataforma + aluguel de energia + um pouco de banda. O valor exato está na cotação da página.
3. Defina nome, símbolo, decimais e suprimento total do token; os decimais aceitam inteiros de 0 a 18, com 6 por padrão.
4. Deixe a rede em «Mainnet». Se quiser conhecer o fluxo, dá para usar a testnet, mas os tokens de lá não têm valor e ficam em outra rede, não na mesma contabilidade.

## Passo a passo

### 1. Abra a página de emissão e conecte a carteira

Abra: [https://tron.gtokentool.com/createToken](https://tron.gtokentool.com/createToken)

Confirme no canto superior direito que a rede é a «Mainnet» e clique em «Conectar carteira»; na janela, escolha a TronLink e autorize. O bloco «Plano de energia» no topo mostra a energia e a banda do endereço atual; sem energia, não é preciso fazer staking — ao clicar em «Começar a criar», a parte que falta é alugada automaticamente pelo preço de mercado.

<figure><img src="../.gitbook/assets/en-tron2-create-connect.png" alt="Conectar carteira"><figcaption><p>Confirme a rede no canto superior direito e conecte a carteira</p></figcaption></figure>

### 2. Escolha o tipo de token

A página oferece dois contratos TRC-20:

* **Token padrão**: um TRC-20 comum, sem taxa nas transferências; a implantação pede cerca de 720.000 de energia.
* **Token com taxa**: cada transferência desconta uma taxa de mercado e uma taxa de queima, com as duas porcentagens definidas na implantação (de 0 a 100 cada) e sem possibilidade de mudança depois; a parte queimada vai para `0xdead`. A implantação pede cerca de 950.000 de energia.

Se você só quer um token comum, escolha o token padrão.

<figure><img src="../.gitbook/assets/en-tron2-create-type.png" alt="Escolha do tipo de token"><figcaption><p>Escolha entre token padrão e token com taxa</p></figcaption></figure>

### 3. Preencha as informações do token

* **Nome completo:** o nome do token, por exemplo `GToken`.
* **Símbolo:** o código exibido em carteiras e sites de cotação, por exemplo `GT`.
* **Decimais:** inteiro de 0 a 18, com 6 por padrão.
* **Suprimento total:** tudo é mintado de uma vez para o endereço do administrador na implantação; o contrato não tem função de mintagem e o total não muda depois.
* **Endereço do administrador:** a carteira que vai deter os tokens, normalmente a conectada. Ela fica registrada como owner do contrato, com apenas duas permissões — transferir a propriedade (transferOwnership) e renunciar a ela (renounceOwnership). Não existe pausar, blacklist nem mudar as taxas.

<figure><img src="../.gitbook/assets/en-tron2-create-fields.png" alt="Preenchimento das informações do token"><figcaption><p>Informações do token</p></figcaption></figure>

### 4. Confira as taxas e crie

No rodapé do formulário aparecem, em tempo real, os custos da implantação:

* **Taxa de implantação:** 500 TRX fixos, cobrados pelo contrato da plataforma.
* **Aluguel de energia:** a energia é alugada automaticamente pelo preço de mercado; um token padrão sai a partir de cerca de 63 TRX, e um token com taxa, mais caro — vale a cotação da página.
* **Banda:** reserve um pouco de TRX para a queima de banda.

Confirme que o total «Estimado» cabe no saldo da carteira, clique em «Começar a criar» e revise a transação na janela da TronLink. Depois da confirmação on-chain, a página mostra o endereço do contrato do novo token e o código-fonte usado na implantação.

<figure><img src="../.gitbook/assets/en-tron2-create-fee.png" alt="Conferência das taxas e criação"><figcaption><p>Confira as taxas e clique em «Começar a criar»</p></figcaption></figure>

### 5. Se precisar abrir o código (opcional)

A página disponibiliza o código Solidity usado na implantação (Solidity v0.8.6, otimizador ativo, 200 rodadas, licença MIT). Enviando esse código para verificação no TronScan, o contrato passa a aparecer como código aberto; o passo a passo está no tutorial «Código-fonte aberto do token».

{% hint style="info" %}
O aluguel de energia varia com o mercado; antes de enviar, considere o total «Estimado» que a página mostra.
{% endhint %}

## Resultado e cuidados

* A implantação deu certo quando a página mostra o endereço do contrato e ele aparece no [TronScan](https://tronscan.org).
* O suprimento total é mintado na implantação e não há mintagem depois.
* No token com taxa, as taxas de mercado e de queima são fixadas na implantação e não mudam; a parte queimada vai para `0xdead`.
* O owner tem apenas as permissões de transferir e renunciar à propriedade, sem pausar, blacklist ou mudança de taxas.
* Testnet e mainnet são redes independentes: os tokens emitidos na testnet não aparecem na mainnet.

## Dúvidas frequentes

### P: Preciso fazer staking de energia antes de emitir?

**R:** Não. Ao clicar em «Começar a criar», a energia que falta é alugada automaticamente pelo preço de mercado. Basta ter TRX na carteira para a taxa da plataforma, o aluguel e a banda.

### P: Quanto TRX preciso ter no total?

**R:** 500 TRX fixos da plataforma, mais aluguel de energia e um pouco de banda. A página mostra o total «Estimado»; não existe um mínimo fixo de TRX.

### P: Dá para mintar mais depois da implantação?

**R:** Não. Tanto o token padrão quanto o com taxa mintam todo o suprimento no construtor, e o contrato não tem método de mintagem.

### P: Como escolher entre token padrão e com taxa?

**R:** Se não precisa de taxa nas transferências, use o token padrão. Se quer descontar taxa de mercado e queima em cada transferência, use o token com taxa — as porcentagens são definidas na implantação e não mudam depois.

### P: Como deixar o contrato com código aberto no TronScan?

**R:** Use o código Solidity fornecido na página (v0.8.6, otimizador com 200 rodadas, licença MIT) e envie para verificação no TronScan; aprovada a verificação, o contrato aparece como código aberto.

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

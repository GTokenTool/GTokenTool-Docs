---
description: Gerar várias carteiras EVM novas no seu navegador de uma vez (endereço + chave privada), com opção de copiar ou baixar em CSV.
---

# Gerar carteiras em lote

A geração em lote entrega um lote de endereços novos, cada um com chave privada e endereço próprios; dá para copiar tudo de uma vez ou baixar uma planilha e usar aos poucos. Tudo acontece no seu navegador: não precisa conectar carteira, não gera transação on-chain e não tem custo. Em compensação, a chave privada nasce nesta máquina, a página não tem opção de criptografia, então exporte e guarde na hora.

## Antes de começar

1. A página da ferramenta de carteiras: [https://www.gtokentool.com/wallet/generate?chainId=56](https://www.gtokentool.com/wallet/generate?chainId=56).
2. Defina quantas carteiras quer: só aceita inteiro a partir de 1, e a página não impõe teto; muitas de uma vez deixam a tabela enorme, então vale gerar por lote.
3. Tenha um lugar offline para guardar: uma pasta local ou um gerenciador de senhas. Nunca envie chave privada por aplicativo de mensagem.
4. São carteiras novas, do tipo hot wallet: deixe nelas só o dinheiro que vai usar agora. Gerar é grátis; Gas só é preciso quando você transferir fundos para os endereços.

## Passo a passo

### 1. Informe a quantidade

Abra a página e preencha “Quantidade a gerar” no cartão “Gerar carteiras em lote”. O campo só aceita números inteiros, no mínimo 1; vazio ou 0 mostra aviso em vermelho, e o botão “Gerar” também barra o envio.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-form.png" alt=""><figcaption><p>Informe a quantidade; antes de gerar, “Copiar tudo” e “Baixar planilha de chaves” ficam cinza</p></figcaption></figure>

### 2. Clique em gerar e receba endereços e chaves

Clique em “Gerar” e o navegador cria a quantidade pedida nesta máquina. Cada linha mostra endereço e chave privada, com “Copiar chave privada” ao lado. A chave privada não passa por servidor, então a velocidade depende só desta máquina.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-result.png" alt=""><figcaption><p>Resultado: uma carteira por linha, endereço em cima e chave privada embaixo (chaves borradas na imagem)</p></figcaption></figure>

### 3. Exporte o backup

Exporte logo depois de gerar. São dois caminhos:

* **Copiar tudo**: copia todas as carteiras para a área de transferência, uma por linha, no formato “chave privada,endereço”.
* **Baixar planilha de chaves**: baixa `wallets-N.csv`, com cabeçalho “chave privada,endereço”; no Excel / WPS abre com duas colunas.

A página mostra um aviso confirmando a cópia ou o download. O resultado fica só na página atual: se você atualizar ou fechar, a lista se apaga — exporte antes de fazer qualquer outra coisa.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-toast.png" alt=""><figcaption><p>Aviso depois de clicar em “Copiar tudo”</p></figcaption></figure>

No rodapé há um lembrete de segurança justamente sobre isso: a chave privada é gerada nesta máquina e não é enviada, mas estar nesta máquina é estar nesta máquina.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-security.png" alt=""><figcaption><p>Lembrete de segurança no rodapé da página</p></figcaption></figure>

## Resultado e cuidados

* A chave privada nasce junto com a carteira e a plataforma não guarda nada; se você atualizar ou fechar a página, a lista se perde sem volta, então exporte na hora.
* Não existe senha nem opção de criptografia: o texto copiado e o CSV baixado são em texto puro. Não deixe em pasta sincronizada nem envie por mensageiro.
* Não conecta carteira, não cobra nada e não envia transação on-chain; o Gas só entra quando você transfere fundos para esses endereços.
* São carteiras EVM comuns: a mesma chave privada vale na BNB Chain, Ethereum, Base, Arbitrum e outras redes EVM, e pode ser importada direto na MetaMask.
* A quantidade é livre, mas muitas de uma vez deixam a tabela enorme; gerar em lotes é mais seguro.
* Se os endereços novos vão receber fundos ou operar robôs, faça primeiro um teste pequeno: confirme a importação da chave privada e o backup antes de aumentar os valores.

## Perguntas frequentes

### P: Gerar carteiras tem custo?

**R:** Não. A geração é local, no navegador, sem transação on-chain e sem taxa de plataforma.

### P: A chave privada é enviada para algum servidor?

**R:** Não. A chave privada só é gerada e exibida nesta máquina, e o arquivo exportado é salvo pelo navegador direto no seu dispositivo.

### P: As carteiras continuam lá depois de atualizar a página?

**R:** Não. O resultado existe só na página atual; atualizar ou fechar a aba apaga tudo, por isso exporte logo com “Copiar tudo” ou “Baixar planilha de chaves”.

### P: Dá para importar as carteiras na MetaMask?

**R:** Dá. É uma carteira EVM comum: basta importar pela chave privada, sem diferença em relação a uma carteira criada na mão.

### P: Quais redes são suportadas?

**R:** A mesma chave privada vale em todas as redes EVM: BNB Chain, Ethereum, Base, Arbitrum, Polygon e outras. Não é preciso gerar uma para cada rede.

### P: Quantas carteiras posso gerar de uma vez?

**R:** O campo só exige “pelo menos 1”, sem teto. Na prática, quanto maior a tabela, mais difícil conferir; gerar dezenas a algumas centenas por lote e exportar antes do próximo é o caminho mais tranquilo.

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

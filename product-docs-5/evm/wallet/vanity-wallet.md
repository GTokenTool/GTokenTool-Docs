---
description: Varre chaves privadas no seu navegador para gerar uma carteira EVM comum com final fácil de lembrar, como 8888.
---

# Carteira vanity

A carteira vanity gera chaves privadas sem parar, deriva o endereço e compara, até o endereço começar ou terminar com o que você pediu (final 8888 é o caso mais comum). O resultado é uma carteira EVM comum, sem permissão extra, que pode ser importada direto na MetaMask.

## Antes de começar

1. A página das ferramentas de carteira EVM: [https://www.gtokentool.com/wallet/vanity?chainId=56](https://www.gtokentool.com/wallet/vanity?chainId=56).
2. O prefixo ou sufixo já definido. Em hexadecimal só existem `0-9` e `a-f`, por exemplo `8888`, `6666` ou `abcd`.
3. Quanto mais caracteres, mais lenta a varredura: 3 caracteres levam alguns segundos, 4 levam cerca de meio minuto e 5 podem levar dezenas de minutos.

## Passo a passo

### 1. Informe o prefixo ou o sufixo

Abra a página e preencha “Sufixo” com os caracteres desejados; se quiser prefixo, preencha “Prefixo (opcional)”, sem o `0x`.

<figure><img src="../../.gitbook/assets/en-wallet-vanity-form.png" alt=""><figcaption><p>Preencha o prefixo / sufixo e comece a varredura</p></figcaption></figure>

### 2. Comece a varredura

Clique em `Iniciar varredura` e o navegador passa a gerar chaves privadas nesta máquina e comparar os endereços. Deixe rodando e não feche a página.

### 3. Guarde o endereço e a chave privada

Quando um endereço com o prefixo/sufixo aparece, a varredura para e a página mostra endereço e chave privada. Clique em `Copiar chave privada` ou `Baixar backup` e guarde offline na hora.

<figure><img src="../../.gitbook/assets/en-wallet-vanity-result.png" alt=""><figcaption><p>Quando encontra, a página mostra endereço e chave privada</p></figcaption></figure>

## Resultado e cuidados

* A carteira vanity é uma carteira EVM comum, sem permissão extra; só o endereço é mais fácil de lembrar e reconhecer.
* A chave privada é gerada nesta máquina e não vai para servidor; mas estar nesta máquina é estar nesta máquina.
* Não envie chave privada por aplicativo de mensagem; em computador compartilhado, apague os dados do navegador depois de usar.
* Endereço vanity costuma ser usado como carteira de robô ou carteira descartável; para valores de longo prazo, use uma hardware wallet.

## Perguntas frequentes

### P: A carteira vanity é segura?

**R:** A chave privada é gerada nesta máquina, igual a uma carteira que você mesmo criou; exporte e guarde offline e trate como hot wallet.

### P: Quanto tempo leva um sufixo de 4 caracteres?

**R:** Depende da combinação: de alguns segundos a dezenas de minutos. Deixe a varredura rodando e não fique atualizando a página.

### P: Serve como carteira principal?

**R:** Serve, mas endereço vanity costuma ir para carteiras de robô ou de pequeno valor; para valores de longo prazo, prefira hardware wallet.

### P: Dá para gerar várias de uma vez?

**R:** Dá: use “Gerar carteiras em lote” para criar um lote de endereços e chaves privadas.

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

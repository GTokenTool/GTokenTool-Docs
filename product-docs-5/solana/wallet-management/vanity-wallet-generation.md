---
description: Gere localmente endereços Solana vanity, com prefixo ou sufixo personalizado, sem taxa de serviço.
---

# Gerar carteira vanity Solana

A ferramenta de **endereços vanity** do GTokenTool gera, por força bruta local, endereços Solana com o prefixo e/ou sufixo que você escolher. Dá para definir se diferencia maiúsculas de minúsculas e quantas threads usar — útil para endereço de recebimento de marca ou para um endereço fácil de reconhecer.

A taxa de serviço da plataforma é **nenhuma**. O conjunto de caracteres é Base58 (58 caracteres), **sem** `0`, `O`, `I` e `l`.

## Tutorial em vídeo

{% embed url="https://youtu.be/2a9Cm-SX23U" %}

## Antes de começar

1. Um computador (navegador de desktop é o ideal; quanto mais threads, mais processamento é consumido).
2. Opcional: uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) para importar depois a chave privada gerada.
3. Esta ferramenta **não precisa de carteira conectada**. Só escolha a rede **Solana Mainnet**.
4. Mantenha prefixo/sufixo curtos: cada caractere a mais aumenta o tempo de forma exponencial.

## Passo a passo

### 1. Abra a página de geração vanity

Abra a página: [https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao](https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao)

Confirme o idioma no canto superior direito e a rede **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-header.png" alt="Página de geração de endereço vanity"><figcaption><p>Geração de endereço vanity (Base58, 58 caracteres)</p></figcaption></figure>

### 2. Preencha prefixo, sufixo e opções

* **Prefixo** / **Sufixo**: preencha conforme a necessidade; pode usar só um dos dois ou os dois (nesse caso, o endereço precisa bater com ambos).
* **Diferenciar maiúsculas de minúsculas**: por padrão “não”; mude para “sim” se precisar da grafia exata.
* **Threads**: 1 / 4 / 8 / 16, com padrão 1. Se a máquina aguentar, aumente para acelerar a busca.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-pattern.png" alt="Prefixo e sufixo"><figcaption><p>Preencha o prefixo e o sufixo do endereço vanity</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-vanity-case-sensitive.png" alt="Ativar diferenciação de maiúsculas"><figcaption><p>Definir “diferenciar maiúsculas de minúsculas” como “sim”</p></figcaption></figure>

{% hint style="warning" %}
Não use caracteres proibidos em Base58: `0`, `O`, `I` e `l`. Padrões longos podem demorar muito para aparecer.
{% endhint %}

### 3. Gere e salve a chave privada

Clique em “Gerar”: a página mostra a quantidade já gerada, a velocidade, a dificuldade e a estimativa de tempo. Assim que o padrão for encontrado, **salve a chave privada na hora** e importe no Phantom ou em outra carteira. Para interromper, clique em “Parar”.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-generate.png" alt="Gerar e parar"><figcaption><p>Threads e “Gerar / Parar”</p></figcaption></figure>

{% hint style="danger" %}
A chave privada é o controle do ativo. Faça backup offline e não mande print em aplicativo de mensagem; se perder, não há como recuperar. Endereço vanity chama mais atenção e exige cuidado redobrado.
{% endhint %}

## Resultado e cuidados

* Quando o endereço alvo e a chave privada aparecem na tela, a geração deu certo.
* Não há taxa de serviço; as operações on-chain depois de importar a carteira continuam exigindo SOL.
* A segurança criptográfica é a mesma de uma carteira comum, mas endereço vanity é alvo mais atraente de phishing e engenharia social.

## Perguntas frequentes

### Q: Um endereço vanity é tão seguro quanto uma carteira comum?

**A:** O algoritmo é o mesmo. Como o endereço chama atenção, guarde a chave privada com mais rigor.

### Q: É cobrado algum valor?

**A:** A geração local do GTokenTool é gratuita. Desconfie de serviços que prometem “endereço vanity em segundos” mediante pagamento.

### Q: Posso usar qualquer caractere?

**A:** Não. É preciso respeitar o Base58, sem `0`, `O`, `I` e `l`.

### Q: Se eu perder a chave privada, dá para recuperar?

**A:** Não. Nenhum serviço central guarda a sua chave: perdida é perdida em definitivo.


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

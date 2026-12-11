---
description: "Criar token em qualquer chain EVM: o bytecode é enviado direto pela sua carteira, ideal para chains novas e de nicho que a plataforma ainda não lista"
---

# Criar token em qualquer rede

A página de criação da plataforma cobre só as redes mais usadas. Se a sua chain não está na lista, use o [token.gtokentool.com](https://token.gtokentool.com/): sem passar pelo contrato da plataforma, o bytecode vai direto para a sua carteira implantar, e serve para qualquer chain EVM que a carteira consiga acessar.

## Diferenças em relação à página da plataforma

| | Criar token em qualquer rede | Página de criação da plataforma |
| --- | --- | --- |
| Redes suportadas | Qualquer chain EVM que a carteira acesse | Redes mais usadas que a plataforma já integra |
| Modelos de token | Token padrão e token só com taxas | 7 tipos de token |
| Como implanta | Bytecode enviado direto pela carteira | Implantação pela página da plataforma |
| Indicado para | Chains novas, de nicho e redes de teste | Projetos comuns em chains conhecidas |

## Preparação

1. Uma carteira EVM, com o RPC e o chainId da rede de destino já adicionados.
2. A moeda nativa da rede, para pagar a taxa de implantação e o Gas on-chain. O FEE no topo da página mostra a taxa desta implantação e aparece depois de conectar a carteira.
3. Informações do token: nome, símbolo, decimais (padrão 18), oferta total e endereço do administrador.

## Passo a passo

### 1. Abra a página e conecte a carteira

Abra o [token.gtokentool.com](https://token.gtokentool.com/), clique em “Conectar carteira” no canto superior direito e troque para a rede de destino na carteira. O “Rede atual” no topo da página mostra a rede em que a carteira está.
<figure><img src="../.gitbook/assets/en-any-connect-2026-12.png" alt=""><figcaption><p>Depois de conectar, o topo mostra o endereço; FEE e rede atual ficam acima da área de criação</p></figcaption></figure>


### 2. Escolha o modelo de token

- **Token padrão**: só nome, símbolo, decimais, oferta total e proprietário, com contrato limpo.
- **Token só com taxas**: parte do token padrão e acrescenta imposto de marketing, imposto de queima e carteira de marketing.
<figure><img src="../.gitbook/assets/en-any-mode-2026-12.png" alt=""><figcaption><p>Com “Token só com taxas” aparecem imposto de marketing, imposto de queima e carteira de marketing</p></figcaption></figure>


### 3. Preencha as informações do token

Preencha, na ordem, nome, símbolo, decimais, oferta total e endereço do administrador. Se escolheu o token só com taxas, informe também o imposto de marketing, o imposto de queima e a carteira de marketing que recebe os valores.

Os “Parâmetros de código aberto” ficam recolhidos por padrão; abra e preencha só se quiser configurá-los agora.
<figure><img src="../.gitbook/assets/en-any-form-2026-12.png" alt=""><figcaption><p>Preencha nome, símbolo, decimais, oferta total e endereço do administrador</p></figcaption></figure>


### 4. Confira a taxa e implante

A página mostra a taxa desta implantação na área FEE; o Gas on-chain é à parte. Confira os dados e clique em “Criar token”; na janela da carteira, confira rede e valor e confirme a transação.
<figure><img src="../.gitbook/assets/en-any-tools-2026-12.png" alt=""><figcaption><p>Depois da implantação, “Ferramentas do token” permite renunciar à propriedade do contrato</p></figcaption></figure>


## Depois da implantação

1. Copie o endereço do contrato e confirme nome e oferta total no explorador de blocos da rede de destino.
2. Use “Importar token” na carteira e cole o endereço do contrato para o saldo aparecer.
3. Se quiser o ícone em ferramentas de cotação, envie os dados seguindo [Adicionar logo ao token](../dai-bi-zen-me-shang-tou-xiang-logo.md).
4. Em “Ferramentas do token”, no fim da página, informe o endereço do token para renunciar à propriedade do contrato.
5. Para negociar, crie a liquidez primeiro; veja [Liquidez e criação de pool](../evm/liquidity/README.md).

## Resultado e cuidados

* A implantação está concluída quando, depois da transação, o endereço do contrato aparece no explorador de blocos da rede de destino.
* O FEE é a taxa de implantação da plataforma; o Gas on-chain é cobrado pela rede, à parte. Em cada chain vale o FEE mostrado na página.
* Nome, símbolo, decimais e oferta total não podem ser alterados depois de gravados no contrato.
* Renunciar à propriedade é irreversível: faça isso só quando tiver certeza de que não vai mexer mais no contrato.
* Emitir é só o começo. Antes de negociar, você ainda precisa criar o pool e adicionar liquidez.

## Perguntas frequentes

### Q: Quais chains posso usar?

Qualquer rede EVM que a carteira consiga adicionar e acessar, inclusive chains novas e de nicho que a plataforma não lista. Redes não EVM (Solana, TON, Sui e Tron) não ficam aqui: use o site de cada uma.

### Q: Qual é a diferença em relação à página de criação da plataforma?

A página da plataforma é organizada por redes integradas e pelos 7 tipos de token, e a implantação é feita por ela. A página de qualquer rede tem só dois modelos, token padrão e token só com taxas, e o bytecode vai direto pela carteira — o que funciona melhor em chains novas.

### Q: Quanto custa?

A área FEE da página mostra a taxa desta implantação, válida depois de conectar a carteira. O Gas on-chain é cobrado pela rede, à parte.

### Q: Depois de implantar, dá para mudar nome ou oferta total?

Não. Nome, símbolo, decimais e oferta total ficam gravados no contrato sem possibilidade de alteração — confira antes de enviar.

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

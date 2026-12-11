---
description: Exporte de graça os endereços e o saldo dos holders de um token Solana, filtrando por ranking ou por saldo mínimo, sem conectar carteira.
---

# Snapshot de token Solana

A ferramenta de snapshot do GTokenTool lê a distribuição de um token no momento atual, filtra os endereços conforme os critérios que você definir e exporta tudo em um arquivo xlsx. É gratuita e não exige conectar carteira.

O snapshot costuma ser usado para distribuir airdrops, definir direito de voto ou listas de recompensa, e também para ver a concentração de holders e identificar as baleias.

## Tutorial em vídeo

{% embed url="https://youtu.be/_0CcJeQTcHs" %}

## Preparação

1. O endereço do contrato (Mint Address) do token que será fotografado.
2. Não precisa conectar carteira e não há cobrança.

## Passo a passo

### 1. Abra a página de snapshot e escolha a mainnet

Abra a página [Snapshot de token](https://sol.gtokentool.com/zh-CN/Token/Snapshot) e escolha **Main** (mainnet) no seletor de rede. Este recurso não precisa de carteira conectada.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-page.png" alt=""><figcaption><p>Abrir a página de snapshot e escolher a mainnet</p></figcaption></figure>

### 2. Informe o endereço do token

Cole em “Endereço do token” o endereço que será fotografado. Quando o token é reconhecido, a página mostra o nome e o ícone logo abaixo — confirme se é o token certo.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-token.png" alt=""><figcaption><p>Informar o endereço e ver as informações do token</p></figcaption></figure>

### 3. Defina os filtros e clique em “Fazer snapshot agora”

Em “Filtro de dados do snapshot”, defina o alcance da exportação:

* **Ranking de posição**: escolha TOP100, TOP500, TOP1000, TOP2000 etc., ou informe em “Quantidade” quantos endereços serão exportados.
* **Saldo mínimo de tokens**: opcional. Preenchido, só ficam os endereços com saldo igual ou acima do valor.

Com tudo definido, clique em “Fazer snapshot agora”.

### 4. Veja e baixe o resultado

Quando o snapshot termina, o resultado aparece na página e pode ser baixado (arquivo xlsx, por padrão com o nome wallets.xlsx) para usar no airdrop ou na análise.

<figure><img src="../../.gitbook/assets/image (531).png" alt=""><figcaption><p>Baixar os dados do snapshot</p></figcaption></figure>

## Resultado e cuidados

* O snapshot está pronto quando a página confirma o download e você tem o arquivo xlsx em mãos.
* Os dados refletem a altura de bloco ou o momento em que o snapshot foi gerado; mudanças de posição depois disso não aparecem no arquivo exportado. Se precisar do dado mais recente, gere outro snapshot.

## Perguntas frequentes

### Q: Que tipos de token o snapshot aceita?

**A:** Todos os tokens no padrão SPL, incluindo token padrão, Token-2022 e token com dividendos para holders.

### Q: Que endereços dá para filtrar?

**A:** Dá para filtrar os endereços entre o Top 100 e o Top 10000, ou definir um saldo mínimo para escolher o público-alvo.

### Q: O resultado pode ser exportado?

**A:** Pode, em arquivo xlsx — prático para distribuir airdrops ou analisar o mercado.

### Q: Os dados do snapshot são confiáveis?

**A:** Os dados se referem a uma altura de bloco ou a um momento específico; depois disso, os saldos podem mudar.

### Q: A ferramenta de snapshot é cobrada?

**A:** Não, é gratuita.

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

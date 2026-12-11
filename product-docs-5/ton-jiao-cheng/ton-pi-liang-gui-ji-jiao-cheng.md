---
description: Reúna o TON ou os Jettons de várias carteiras em um único endereço.
---

# Como fazer coleta em lote na TON

A ferramenta de coleta em lote leva o TON ou os Jettons de várias carteiras para um mesmo endereço de destino: cole as frases de recuperação ou chaves privadas das carteiras de origem, defina o destino e o valor, e a ferramenta assina e envia carteira por carteira, localmente. Perfeita para trazer de volta ao cofre principal o saldo espalhado em carteiras menores.

Cada página processa até **200** carteiras; cada carteira coletada com sucesso paga **0.02 TON** de taxa da plataforma, com previsão de cerca de **0.001 TON por carteira** de custo de rede. As chaves privadas ficam apenas na memória da página, para assinatura local, e não são enviadas.

## Antes de começar

1. Um endereço TON para receber os ativos.
2. As frases de recuperação ou chaves privadas das carteiras de origem, uma por linha. De preferência, use só carteiras temporárias de coleta e nunca cole a chave da carteira principal.
3. Deixe um pouco de TON em cada carteira de origem para a taxa de rede; na coleta de TON, a ferramenta reserva automaticamente um pouco de Gas.
4. Para coletar Jettons, tenha o endereço do contrato principal do token; para TON, deixe em branco.

## Passo a passo

### 1. Abra a página de coleta em lote

Abra: [https://ton.gtokentool.com/collection](https://ton.gtokentool.com/collection)

A coleta em lote não exige conectar a carteira principal: os ativos vêm das carteiras coladas abaixo, e o endereço de destino é informado à parte.

<figure><img src="../.gitbook/assets/ton-batch-collect-open-2026-12.png" alt="Configurações da coleta"><figcaption><p>Entrada das configurações de coleta</p></figcaption></figure>

### 2. Defina o destino da coleta

* **Endereço do contrato do token:** em branco coleta TON; preenchido com o contrato principal de um Jetton, coleta aquele token.
* **Coletar para:** o endereço que recebe os ativos; todas as carteiras de origem selecionadas transferem para ele.
* **Quanto transferir por carteira:** em branco significa o **saldo inteiro** do ativo; também aceita um valor fixo.
* **Ativo da coleta:** a página mostra se é TON ou um Jetton e a taxa de serviço estimada.

Na coleta de TON, a taxa da plataforma e o Gas da rede saem da carteira de origem; na coleta total, a última transação leva o saldo restante, deixando a carteira de origem zerada.

<figure><img src="../.gitbook/assets/ton-batch-collect-target-2026-12.png" alt="Definição do destino da coleta"><figcaption><p>Em destaque: informe o endereço de coleta</p></figcaption></figure>

### 3. Importe as carteiras de origem

Em «Importar carteiras de origem», cole frases de recuperação ou chaves privadas, uma por linha. As chaves ficam apenas na memória da página, para assinatura local: não são enviadas, não são gravadas e não vão para servidor nenhum.

Depois de importar, a página mostra «N carteiras reconhecidas» e «N carteiras executáveis», listando endereço, versão da carteira e saldo de cada uma. As capturas mostram só o resultado do reconhecimento e a lista, sem as frases de recuperação.

Carteiras recém-criadas podem aparecer como «não ativadas»: a primeira coleta implanta e ativa a carteira automaticamente, então ela precisa ter TON suficiente para a implantação inicial e o Gas — a página indica o saldo mínimo.

<figure><img src="../.gitbook/assets/ton-batch-collect-wallets-2026-12.png" alt="Importação das carteiras de origem"><figcaption><p>Em destaque: quantidades reconhecidas/executáveis; abaixo, a lista de carteiras</p></figcaption></figure>

### 4. Confira as taxas e comece a coleta

* **Taxa de serviço:** 0.02 TON por carteira coletada com sucesso;
* **Previsão de custo de rede:** cerca de 0.001 TON por carteira;
* a taxa só é cobrada das carteiras que coletam com sucesso; endereços com problema não são cobrados.

Confira o endereço de destino, a quantidade de carteiras executáveis e o total da taxa e clique em «Iniciar coleta». A ferramenta assina e envia carteira por carteira e, no fim, mostra o resultado de cada uma.

<figure><img src="../.gitbook/assets/ton-batch-collect-ready-2026-12.png" alt="Início da coleta"><figcaption><p>Em destaque: confira as taxas acima e clique em «Iniciar coleta»</p></figcaption></figure>

## Resultado e cuidados

* A coleta de uma carteira terminou quando a página indica sucesso e o saldo do endereço de destino aumenta.
* Cada página processa até 200 carteiras; acima disso, faça em partes.
* Cada carteira coletada com sucesso custa 0.02 TON de taxa, mais o Gas da rede; carteiras com falha não pagam taxa.
* Na coleta total de TON, o saldo da origem fica zerado; se quiser guardar um pouco de Gas, informe um valor fixo em «Quanto transferir por carteira».
* As chaves são usadas só localmente, mas ainda assim prefira carteiras temporárias e faça um teste em poucas carteiras primeiro.

## Dúvidas frequentes

### P: A chave privada é enviada para algum lugar?

**R:** Não. Ela fica apenas na memória desta página, para assinatura local, sem upload, gravação em disco ou envio a servidor.

### P: Por que algumas carteiras falham na coleta?

**R:** Normalmente por saldo insuficiente para a taxa e o Gas, endereço ou chave em formato inválido, ou rede congestionada. Corrija os endereços com problema e execute de novo.

### P: Para que servem os 0.02 TON?

**R:** É a taxa da plataforma por carteira coletada com sucesso; o Gas da rede é separado, e carteiras com falha não pagam.

### P: Dá para deixar um saldo na carteira de origem?

**R:** Dá. Informe um valor fixo em «Quanto transferir por carteira»: a ferramenta transfere só aquilo e o restante fica na origem.

### P: Coletar Jettons leva o TON junto?

**R:** Não leva os ativos em TON, mas cada carteira de origem ainda precisa de TON para pagar o Gas da rede.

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

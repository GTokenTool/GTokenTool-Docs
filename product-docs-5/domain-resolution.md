---
description: Compre um domínio na GoDaddy e aponte um CNAME para o GTokenTool.
icon: globe
---

# Tutorial de resolução de domínio

## Comprar um domínio na GoDaddy

### 1. Abra a GoDaddy e crie uma conta

[Ir para a GoDaddy](https://www.godaddy.com/pt-br)

![Página inicial da GoDaddy em português e busca de domínio](.gitbook/assets/domain-godaddy-home-pt.png)

Página inicial da GoDaddy（Brasil - Português）. Navegação: Domínios, Sites, Email, Hospedagem. Placeholder: “Digite o domínio que você deseja”. Botão: **Pesquisar domínios**. Canto superior direito: **Iniciar sessão**.

### 2. Confira o rodapé（idioma e links legais）

O rodapé público atual mostra o seletor de idioma/moeda e links legais. **Não há logotipos de métodos de pagamento** no rodapé público（nem no carrinho sem conta）. Não procure ícones de pagamento que já não estão lá.

![Rodapé da GoDaddy（português）](.gitbook/assets/domain-godaddy-footer-pt.png)

Rodapé（português）: “Brasil - Português”, USD $, Informações legais, Política de Privacidade, Cookies, “Não é permitida a venda das minhas informações pessoais.” Sem logotipos de pagamento.

### 3. Pesquise o domínio desejado

Digite o nome na busca. O exemplo abaixo usa um nome fictício só para o tutorial.

![Resultados da pesquisa de domínio GoDaddy（português）](.gitbook/assets/domain-godaddy-search-pt.png)

Pesquisa de domínio（português）. Abas: RESULTADOS, HISTÓRICO, FAVORITOS, DOMÍNIOS PREMIUM. “ÓTIMO NOME”, **Adicionar ao carrinho**. Os preços na tela seguem as ofertas atuais da GoDaddy.

### 4. Abra o carrinho

Depois de escolher um domínio, abra o carrinho. O carrinho público pode ser visto sem iniciar sessão. **Pare antes do pagamento.**

![Carrinho da GoDaddy（UI em inglês）](.gitbook/assets/domain-godaddy-cart-en.png)

A captura do carrinho público está em inglês（Your Cart, Ready for Checkout）. Formulário de pagamento/cartão não foi aberto. O carrinho também não mostra logotipos de métodos de pagamento.

### 5. Conclua o pagamento na GoDaddy

Quando estiver pronto, continue o checkout na GoDaddy e pague lá. Este tutorial não descreve entrada de cartão nem compra concluída.

## Apontar o domínio para o GTokenTool

### 1. Meus produtos e DNS exigem login

Abrir [Meus produtos](https://account.godaddy.com/products?go_redirect=disabled) sem conta leva à página de login. **Meus produtos, o editor de DNS, adicionar CNAME e salvar o registro não podem ser mostrados sem uma conta GoDaddy.** Não inventamos essas telas.

![Muro de login da GoDaddy（Meus produtos）](.gitbook/assets/domain-godaddy-login-wall.png)

Sign In to Your Account - GoDaddy（inglês）. Só confirma o muro de login — a UI de DNS não foi aberta.

Depois de entrar com sua conta: **My Products** → selecione o domínio → **DNS** → **Add New Record**.

### 2. Adicionar o CNAME（após o login）

Na página de DNS（login obrigatório）:

* **Type:** CNAME
* **Name:** `ido`
* **Value:** `dns.gtokentool.com`
* Salve o registro.

### 3. Console GTokenTool — configurações de domínio

No console do GTokenTool, abra as configurações de domínio, digite `ido.seu-dominio` e confirme. **Essa etapa do console também precisa de sessão/carteira no site do produto**, então não há captura pública.

### 4. Resolução concluída

Um domínio recém-comprado pode levar cerca de uma hora para propagar（muitas vezes \~10 minutos）. Depois abra `ido.seu-dominio` para o site IDO. Se após uma hora ainda falhar, fale com o suporte.

### Conectar-se ao GTokenTool

* **💬 Comunidade no Telegram**: [Entre no grupo oficial](https://t.me/gtokentool)
* **🐦 X (Twitter)**: [Siga as novidades](https://x.com/gtokentool)
* **📚 Documentação**: [Ler docs](https://docs.gtokentool.com/pt)
* **💻 Código aberto**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Tutoriais em vídeo**: [YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Aviso de risco
>
> O GTokenTool pode modificar, alterar ou retirar este aviso a qualquer momento, a seu exclusivo critério e por qualquer motivo, sem aviso prévio.
>
> As informações acima são apenas para referência. O GTokenTool não recomenda nem garante nenhum ativo virtual, produto ou promoção nesta plataforma. Os preços de ativos virtuais são altamente voláteis e negociá-los envolve risco significativo. **Invista com cuidado.**

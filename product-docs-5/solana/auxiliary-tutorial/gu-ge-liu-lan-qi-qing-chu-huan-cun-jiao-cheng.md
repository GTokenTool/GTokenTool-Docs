---
description: Apague os dados de um único site no Chrome para resolver cache estranho do GTokenTool ou da extensão de carteira.
---

# Limpar cache do Chrome

Quando a página fica em branco, mostra a interface antiga ou dá erro ao conectar a carteira, o primeiro passo é apagar os dados do site **sol.gtokentool.com** (ou do site em questão) e recarregar com força. Não é preciso apagar todo o histórico do navegador.

## Antes de começar

1. Use o Google Chrome (no Edge os passos são parecidos).
2. Confirme o domínio do site a limpar (por exemplo, `sol.gtokentool.com`).
3. Se houver formulário preenchido e não salvo, faça backup antes. Em geral a limpeza de “dados de um site” não afeta os dados da carteira de extensão, mas confirme antes que a carteira está com backup.

## Passo a passo

### 1. Abra configurações → privacidade e segurança

Menu do Chrome → **Configurações** → **Privacidade e segurança**.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-27-55.png" alt="" width="238"><figcaption></figcaption></figure>

### 2. Entre em configurações de sites / cookies

Abra **Configurações do site** (ou “Cookies e dados do site”).

<figure><img src="../../.gitbook/assets/en-solaux-chrome-settings-sidebar.png" alt="" width="218"><figcaption></figcaption></figure>

### 3. Veja permissões e dados por site

Entre na lista “Ver permissões e dados armazenados em seu dispositivo por site”.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-privacy-and-security.png" alt=""><figcaption></figcaption></figure>

### 4. Busque e apague o site alvo

Busque `gtokentool` ou o domínio exato → abra o site → **Apagar dados** / limpar.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-site-settings.png" alt=""><figcaption></figcaption></figure>

### 5. Volte ao site e recarregue com força

Abra o GTokenTool de novo e use `Ctrl+Shift+R` (macOS: `Cmd+Shift+R`) para forçar a atualização; depois conecte a carteira e tente outra vez.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-all-sites-gtokentool.png" alt=""><figcaption></figcaption></figure>

## Resultado e cuidados

* Também dá para clicar no cadeado da barra de endereço → configurações do site → apagar dados; o caminho muda um pouco conforme a versão do Chrome.
* Se o problema estiver na extensão da carteira, abra `chrome://extensions` e confirme que a Phantom está ativa e é a extensão oficial; se precisar, redefina apenas a autorização daquele site, sem “redefinir a carteira” por conta própria.

## Perguntas frequentes

### Q: Limpar o cache apaga a seed phrase?

**A:** Apagar cookies/armazenamento local do site normalmente não remove a carteira dentro da extensão Phantom; a seed phrase continua dependendo do seu backup offline. Se você já usou sincronização do navegador, avalie à parte o risco dessa sincronização.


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

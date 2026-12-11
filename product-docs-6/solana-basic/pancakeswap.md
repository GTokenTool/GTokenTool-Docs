---
description: "Добавление и вывод ликвидности V2 на PancakeSwap: подключение кошелька, выбор пары, одобрение и вывод ликвидности."
---

# PancakeSwap: добавление и вывод ликвидности

PancakeSwap — самый популярный DEX в сети BSC. Ниже описан стандартный процесс для V2: вы собираете пару из своего токена и базового токена (BNB, USDT и т. п.) и добавляете ликвидность. Вывод ликвидности выполняется на той же странице.

## Что понадобится

1. EVM-кошелёк ([инструкция по установке MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), переключённый на BSC.
2. Немного BNB на оплату газа и оба токена, которые вы хотите добавить в пул.
3. Адрес контракта токена — проверьте его, чтобы не выбрать фальшивку с таким же названием.
4. Представление о начальной цене: в пуле V2 цена задаётся соотношением внесённых сумм.
5. Токены с налогом на перевод, дивидендами или ограничением на один адрес можно добавлять только в V2, но не в V3.

## Пошаговая инструкция

### 1. Подключите кошелёк

Откройте PancakeSwap: [https://pancakeswap.finance/?chain=bsc](https://pancakeswap.finance/?chain=bsc) и нажмите «Подключить кошелёк» в правом верхнем углу.

<figure><img src="../.gitbook/assets/en-solb-pancake-home.png" alt=""><figcaption><p>Открываем PancakeSwap</p></figcaption></figure>

Выберите MetaMask и подтвердите подключение в кошельке.

<figure><img src="../.gitbook/assets/en-solb-pancake-connect-wallet.png" alt=""><figcaption><p>Выбираем кошелёк</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-wallet-connected.png" alt=""><figcaption><p>Подключение выполнено</p></figcaption></figure>

### 2. Откройте страницу ликвидности и выберите V2

В меню выберите «Заработать» → «Ферма / Ликвидность» или сразу откройте [страницу позиций ликвидности](https://pancakeswap.finance/liquidity/positions).

<figure><img src="../.gitbook/assets/en-solb-pancake-liquidity-pools.png" alt=""><figcaption><p>Переходим в раздел ликвидности</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-positions.png" alt=""><figcaption><p>Страница позиций ликвидности</p></figcaption></figure>

Нажмите «Добавить ликвидность».

<figure><img src="../.gitbook/assets/en-solb-pancake-add-liquidity.png" alt=""><figcaption><p>Добавление ликвидности</p></figcaption></figure>

### 3. Выберите торговую пару

Выберите два токена: обычно слева BNB или USDT, справа — ваш собственный токен.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-pair.png" alt=""><figcaption><p>Выбираем торговую пару</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-token-search.png" alt=""><figcaption><p>Ищем свой токен</p></figcaption></figure>

После выбора пары обязательно нажмите «Добавить ликвидность V2». V3 подходит только для стандартных токенов; токены с механиками нужно добавлять в V2.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-v2.png" alt=""><figcaption><p>Выбираем V2</p></figcaption></figure>

### 4. Введите суммы, одобрите токены и добавьте ликвидность

Введите суммы для обеих сторон пары согласно вашему плану. Их соотношение и есть начальная цена: например, 1000 USDT и 1000 токенов дают стартовую цену 1 USDT за токен.

<figure><img src="../.gitbook/assets/en-solb-pancake-enter-amounts.png" alt=""><figcaption><p>Вводим суммы для обеих сторон</p></figcaption></figure>

Одобрите по очереди USDT и свой токен.

<figure><img src="../.gitbook/assets/en-solb-pancake-enable-usdt.png" alt=""><figcaption><p>Одобряем токены</p></figcaption></figure>

После успешного одобрения нажмите «Добавить» и подтвердите транзакцию в кошельке. Когда всё готово, вернитесь на страницу ликвидности — там появится информация о пуле.

<figure><img src="../.gitbook/assets/14.jpg" alt=""><figcaption><p>Ликвидность добавлена</p></figcaption></figure>

### 5. Выведите ликвидность

На странице ликвидности найдите свою позицию и нажмите «Управление парой».

<figure><img src="../.gitbook/assets/en-solb-pancake-position-actions.png" alt=""><figcaption><p>Управление позицией</p></figcaption></figure>

Нажмите «Удалить».

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-form.png" alt=""><figcaption><p>Вывод ликвидности</p></figcaption></figure>

Выберите долю вывода: 50% — половина, `Макс.` — все 100%.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-percentage.png" alt=""><figcaption><p>Выбираем долю вывода</p></figcaption></figure>

Нажмите одобрение и подтвердите его в кошельке.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-enable.png" alt=""><figcaption><p>Одобрение</p></figcaption></figure>

<figure><img src="../.gitbook/assets/19.jpg" alt=""><figcaption><p>Подтверждение в кошельке</p></figcaption></figure>

Снова нажмите «Удалить» и последовательно подтвердите транзакции — ликвидность будет выведена. После возврата на страницу ликвидности позиция исчезнет.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-confirm.png" alt=""><figcaption><p>Подтверждаем вывод</p></figcaption></figure>

<figure><img src="../.gitbook/assets/21.jpg" alt=""><figcaption><p>Ждём подтверждения в сети</p></figcaption></figure>

<figure><img src="../.gitbook/assets/22.jpg" alt=""><figcaption><p>Готово</p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.jpg" alt=""><figcaption><p>Подтверждение в кошельке</p></figcaption></figure>

<figure><img src="../.gitbook/assets/24.jpg" alt=""><figcaption><p>Ликвидность выведена</p></figcaption></figure>

## Результат и важные замечания

* После добавления ликвидности вы получаете LP-токены и зарабатываете комиссии этой пары пропорционально своей доле.
* Вывести можно только свою долю — ликвидность других участников пула остаётся нетронутой.
* Не переводите токены напрямую на адрес пула: чтобы добавить ликвидность, используйте только «Добавить ликвидность».
* Чем больше пул, тем плавнее проходят сделки. Одна сделка в PancakeSwap обычно не может превысить 25% резервов пула, поэтому при маленьком пуле часто появляется ошибка «недостаточно ликвидности».
* Токены с налогом на перевод, дивидендами или колбэками можно добавлять только в V2; в V3 они могут работать неправильно.

## Часто задаваемые вопросы

### Вопрос: сколько токенов нужно для первого добавления в пул?

**Ответ:** жёстких требований нет — исходите из токеномики и плана по цене. Обычно рекомендуем делать пул не меньше 300 U или 1 BNB, тогда сделки проходят плавнее.

### Вопрос: что значит «недостаточно ликвидности»?

**Ответ:** пул слишком мал, и объём сделки превышает допустимую для него долю. Уменьшите сумму или продолжайте добавлять ликвидность, чтобы увеличить пул.

### Вопрос: можно ли вывести чужую ликвидность?

**Ответ:** нет. Вы можете вывести только принадлежащую вам долю LP; средства других участников пула не затрагиваются.

### Вопрос: можно ли просто перевести токены на адрес пула?

**Ответ:** нет. Такой перевод используют арбитражные боты. Правильный способ — «Добавить ликвидность» в PancakeSwap.

### Вопрос: как выбрать между V2 и V3?

**Ответ:** токены с налогом на перевод, дивидендами или другими механиками можно добавлять только в V2; V3 сейчас подходит только для стандартных токенов.

## Связаться с GTokenTool

* **Сообщество в Telegram**: [Присоединиться к официальной группе](https://t.me/gtokentool)
* **Twitter (X)**: [Следите за новостями](https://x.com/gtokentool)
* **Документация**: [Открыть документацию GitBook](https://docs.gtokentool.com/)
* **Открытый код**: [Перейти в репозиторий GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Видеоинструкции**: [Подписаться на канал YouTube](https://www.youtube.com/@GTokenTool)

> **Предупреждение о рисках и отказ от ответственности**
>
> GTokenTool оставляет за собой право в любое время по своему усмотрению изменять, дополнять или отменять это уведомление по любой причине без предварительного уведомления.
>
> Приведённая выше информация носит справочный характер. GTokenTool не рекомендует и не гарантирует какие-либо виртуальные активы, продукты или акции на этой платформе. Цены на виртуальные активы сильно колеблются, инвестиции и торговля ими сопряжены с высоким риском. **Инвестируйте осторожно.**

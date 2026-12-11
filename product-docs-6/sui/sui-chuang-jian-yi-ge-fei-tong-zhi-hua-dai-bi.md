---
description: "Создание NFT в Sui: пример выпуска невзаимозаменяемого токена через модуль Move."
---

# Создание невзаимозаменяемого токена в Sui

В Sui всё является объектом, а объекты уникальны, незаменяемы и имеют владельца, поэтому технически достаточно опубликовать базовый тип, чтобы создать конкретный NFT. Ниже приведён пример модуля Move, который можно сразу запустить в Devnet: он показывает эмиссию NFT, перевод, обновление описания и сжигание.

## Видеоурок

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Что понадобится

1. Установленные Sui CLI и среда разработки Move.
2. Переключение на Devnet для тестов, чтобы случайно не навредить в Mainnet.
3. Тестовый адрес кошелька и тестовые SUI для оплаты газа.

## Пошаговая инструкция

### 1. Напишите модуль NFT

Создайте модуль Move; пример кода:

```html
module examples::devnet_nft {
    use sui::url::{Self, Url};
    use std::string;
    use sui::object::{Self, ID, UID};
    use sui::event;
    use sui::transfer;
    use sui::tx_context::{Self, TxContext};

    /// An example NFT that can be minted by anybody
    struct DevNetNFT has key, store {
        id: UID,
        /// Name for the token
        name: string::String,
        /// Description of the token
        description: string::String,
        /// URL for the token
        url: Url,
        // TODO: allow custom attributes
    }

    // ===== Events =====

    struct NFTMinted has copy, drop {
        // The Object ID of the NFT
        object_id: ID,
        // The creator of the NFT
        creator: address,
        // The name of the NFT
        name: string::String,
    }

    // ===== Public view functions =====

    /// Get the NFT's `name`
    public fun name(nft: &DevNetNFT): &string::String {
        &nft.name
    }

    /// Get the NFT's `description`
    public fun description(nft: &DevNetNFT): &string::String {
        &nft.description
    }

    /// Get the NFT's `url`
    public fun url(nft: &DevNetNFT): &Url {
        &nft.url
    }

    // ===== Entrypoints =====

    /// Create a new devnet_nft
    public fun mint_to_sender(
        name: vector<u8>,
        description: vector<u8>,
        url: vector<u8>,
        ctx: &mut TxContext
    ) {
        let sender = tx_context::sender(ctx);
        let nft = DevNetNFT {
            id: object::new(ctx),
            name: string::utf8(name),
            description: string::utf8(description),
            url: url::new_unsafe_from_bytes(url)
        };

        event::emit(NFTMinted {
            object_id: object::id(&nft),
            creator: sender,
            name: nft.name,
        });

        transfer::public_transfer(nft, sender);
    }

    /// Transfer `nft` to `recipient`
    public fun transfer(
        nft: DevNetNFT, recipient: address, _: &mut TxContext
    ) {
        transfer::public_transfer(nft, recipient)
    }

    /// Update the `description` of `nft` to `new_description`
    public fun update_description(
        nft: &mut DevNetNFT,
        new_description: vector<u8>,
        _: &mut TxContext
    ) {
        nft.description = string::utf8(new_description)
    }

    /// Permanently delete `nft`
    public fun burn(nft: DevNetNFT, _: &mut TxContext) {
        let DevNetNFT { id, name: _, description: _, url: _ } = nft;
        object::delete(id)
    }
}
```

### 2. Опубликуйте модуль и выпустите NFT

Опубликуйте модуль через Sui CLI, затем вызовите `mint_to_sender`, передав название, описание и URL изображения, — NFT будет выпущен и перейдёт на адрес вызывающего.

## Результат и важные замечания

* После публикации модуля можно вызывать функцию эмиссии: NFT существует как объект, его можно передавать, обновлять описание или сжигать.
* Поле `url` в примере только для демонстрации; в реальном проекте используйте надёжное хранилище изображений.
* Сначала протестируйте в Devnet и только после проверки логики разворачивайте в Mainnet.
* Пример рассчитан на разработчиков и требует базовых навыков работы с Move и командной строкой.

## Часто задаваемые вопросы (FAQ)

### Q: Можно ли использовать пример сразу в Mainnet?

**A:** Можно, но сначала проверьте его в Devnet и замените имя модуля, события и схему прав на свои.

### Q: Где хранится изображение NFT?

**A:** В примере сохраняется только URL; изображение должно лежать в публично доступном хранилище (например, IPFS или фотохостинг) — в блокчейне хранится лишь ссылка.

### Q: Как сделать NFT неизменяемым?

**A:** Не открывайте наружу функции изменения вроде `update_description` или удалите соответствующие точки входа из модуля — тогда метаданные останутся неизменными.

## Связь с GTokenTool

* **Telegram-сообщество**: [Присоединиться к официальной группе](https://t.me/gtokentool)
* **Twitter (X)**: [Следить за новостями](https://x.com/gtokentool)
* **Официальная документация**: [Открыть документацию GitBook](https://docs.gtokentool.com/)
* **Открытый исходный код**: [Перейти в репозиторий GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Видеоуроки**: [Подписаться на канал YouTube](https://www.youtube.com/@GTokenTool)

> **Предупреждение о рисках и отказ от ответственности**
>
> GTokenTool вправе по своему усмотрению в любое время изменить, дополнить или отменить это уведомление без предварительного оповещения.
>
> Информация носит справочный характер. GTokenTool не даёт рекомендаций и гарантий в отношении любых виртуальных активов, продуктов или промоакций на платформе. Курс виртуальных активов крайне изменчив, инвестиции и торги связаны с высоким риском. **Инвестируйте осторожно.**

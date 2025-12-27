### <a name="_b7urdng99y53"></a>**Название задачи:**  MVP открытия депозита через интернет-банк и сайт
### <a name="_hjk0fkfyohdk"></a>**Автор:** Дмитрий Лавров
### <a name="_uanumrh8zrui"></a>**Дата:** 13.12.2025
### <a name="_3bfxc9a45514"></a>**Функциональные требования**
Опишите здесь верхнеуровневые Use Cases. Их нужно оформить в виде таблицы с пошаговым описанием:

|**№**|**Действующие лица или системы**|**Use Case**|**Описание**|
| :-: | :- | :- | :- |
| 1 | Новый клиент, Сайт | Просмотр депозитов (Сайт) | На сайте новый клиент видит список доступных депозитов с актуальными ставками |
| 2 | Новый клиент, Сайт | Заявка на депозит (Сайт) | Клиент может подать заявку на депозит, оставив свой номер телефона и Ф. И. О |
| 3 | Менеджер кол-центра | Обработка заявки (Кол-центр) | Менеджер кол-центра видит входящие заявки, по ним звонит клиентам. Изучив заявку в системе кол-центра, менеджер может предложить особые условия. После звонка новому клиенту необходимо прийти в отделение для идентификации |
| 4 | Клиент банка, Интернет-банк | Просмотр депозитов (ИБ) | В интернет-банке клиент видит список доступных депозитов с актуальными ставками и персонализированные ставки лично для него |
| 5 | Клиент банка, Интернет-банк | Открытие депозита (ИБ) | Клиент может подать заявку на открытие депозита, указав счёт и сумму депозита. Операцию необходимо будет подтвердить с помощью СМС-кода |
| 6 | Менеджер бэк-офиса, АБС | Обработка открытия депозита | Менеджер бэк-офиса обрабатывает заявку на открытие депозита на этапе MVP, подтверждает условия депозита в АБС. Клиент получает СМС-уведомление после подтверждения размера ставки по депозиту и после открытия депозита |
| 7 | Сотрудник бэк-офиса | Управление ставками | Сотрудники бэк-офиса депозитов и кредитов должны иметь возможность работать со ставками по депозитам |
### <a name="_u8xz25hbrgql"></a>**Нефункциональные требования**
Опишите здесь нефункциональные требования и архитектурно значимые требования.

|**№**|**Требование**|
| :-: | :- |
| 1 | **Usability:** Пользователи при работе должны видеть привычные цвета и брендированные элементы. Придерживаться системы дизайна для приложений, которая принята в компании |
| 2 | **Reliability:** Доступность 99.9%. Работа при отказе одного ЦОД (resilience при -1 ЦОД) |
| 3 | **Reliability:** База АБС уже перегружена, нельзя давать на неё дополнительную нагрузку. Учитывать, что АБС масштабируется только вертикально |
| 4 | **Reliability:** Предусмотреть равномерное горизонтальное масштабирование и распределение запросов между серверами |
| 5 | **Performance:** Отклик по всем операциям клиента должен занимать миллисекунды |
| 6 | **Supportability:** Использовать технологии, которые уже есть в банке. Новые технологии должны быть совместимы с существующими платформами. Желательно наличие экспертизы внутри банка |
| 7 | **Supportability:** Для очередей использовать Kafka (требуется выделение микросервиса депозитов из ИБ, т.к. текущая версия ИБ несовместима с Kafka) |
| 8 | **Supportability:** Предусмотреть разработку документации для дальнейшего расширения системы |
| 9 | **Supportability:** Можно использовать базы данных MS SQL и Oracle |
| 10 | **Restrictions:** Данные необходимо защищать с помощью механизма шифрования трафика (на сайте и в интернет-банке) |
| 11 | **Restrictions:** Банки не могут принимать новых клиентов без личной проверки документов (требование регулятора) |
| 12 | **Restrictions:** Нельзя давать прямую нагрузку интернет-банка на API АБС в новом процессе (БД АБС перегружена) |
### <a name="_qmphm5d6rvi3"></a>**Решение**
Приведите диаграммы контекста и контейнеров в модели C4. Опишите там основные компоненты и интеграции всех элементов решения. 
<a href="https://www.plantuml.com/plantuml/png/bLLDJ-DM5DtdLxXiwaZvs7JLHOMAs1K9jMgtA1yMH7MSo7PKs8M2-6WZqbP8bQeEY1cDPXj2F1YJcB_m_1VcbymvbnWxRp9eq8mcUI_tddVkkUVUMVNyckltsdRXgvRJi7jDozZn_QxtRRNgrdwhRBVydLwzvrbke-FubkDN6frsjMlN7EQKFRzfj-hLjM_AcxpwUUE7Qhlc-PQBgwqrPkpwbIxH2txBjor3dQjGZTHDqiU_K_mP6IfIiPeblwj0HSa-FaV6X_wviV7Bfg5Y7AEad_o9pp0P6cg2g0V4t-A8o4BXQqDTudoV370Ngx4Q2TAz2WkRbkjr79FaIyRAiZ2UL_ZRVqp06JGCTGrgCx0QbN849EKiEKNOdKPZfPW-rRIw7Q_bhxUxTcVFieXyHGW0721dXkH8C74Wnv66H6R2vurw48N6O3XK0LY9Cho8HBZGuDzRS1fcTncHXcirNyI3HUBh96L12QYui3d72Hn8bjSpg17m06xW1Vf1SbGnaWDylsSoDSgurDsQqzZvOYv1zZ1RXji7dFVPWPJ6DJAdEBpFgCJgHbwEsIkyJL-yWZedhErA0DXl-irKxm3JPovQcGobfn5x3U0_7aN0ZyEissCK5kHzUWUE0LyItN0zvUz_gR_LLR7mqnu6e6tMjxSy-OP2D0RFspfpmILlMDIJ2rIK6PKz9zGXYmOkOg3gG0CZHz1caqaRPOxOCwq1WeLZpdN4olMKF5FVYTuHcv0nKU5SzNz4cnF13V1KLZcecEfVmGzvZwHOVWjJqRRMTtspLlTOlAXfc6iTrpA-hpc_jfpjegZobXm9hpioBmufbpWqnzIDeypQU4jBIIuLO3Qd2DKSgP0rv9dubcqrEjB0rtDlHcnsMSKqFTE13VNdKoBLvAUMrliVLL1miTTfQkzFEYdgCNwCL7GEKbta_QY2hCumRLLCmFHU01OsMVaxpVk57orxlWyNx7afMFiC4LL2pfg-TiBvEjGtKsuBXPHvwSmk7r5z4n1YEMjzjMe5ODGPJsOP-RJb4y17d8JvZ3FecfMc_BGYm0qlQZjKUv0kfsBXYzSYiRMTg7S3YSVazndjn027L4i8K3s6vPKd8Tf0PDRafC3vAUM6cn97cEMOvEn_aVLTzxOfCp6XkY0ofbyv8zacBuA4XimHJst7bAIVOg8lo0HxkaV__vSXpyxquaNqj9CkKXkZOgY2qr12kTBODROhdJlKToOhz0wbZIcJjiIMTr2cIep1TIAxxH65YUmzlJ6MVKqmdCo5KHcKs6VExG2z3YdQgkKqUstx8m00">Диаграмма контекста</a>
<a href="https://www.plantuml.com/plantuml/png/lLXVJzjM57_Ff_3G7gWKoCkU9argALL7LzQqbEsnSfnRi73io7RQeQaIRTUn2jG_KwLDqpR6f6clQKX6291-XUkli4-oyvDFOj_BnI6jD2f1S-FpE-Tt_bzVZc8xZ5iDh_IHwpjUgowizJXkHfzMAg7zS7xDZTTRjLOaGYVmO-77yqxGg3GzsuVCN1JNFRTMkVh9N1L7gyitAmqxYaL8H_UkaeJj-YASRmA_5Bkn9opvHlPbMnuaM_JxXFwrBJcGGtcQF94zUIHFPO--6igEzU_M6slvgwebX_JL8DbATkXlFtbfoIuz-OwUEQIFJmWWsOOG7HvQ10uaV0JIapdvblISoa6fL1LX5FYp85EsPkGU0HmdkmH2ocGRGlWyW-z-aSS4r0FK-OYoNRRaFv0YwHV9SthmI34ssTLCdRbKAgriadyQznQ2bb-tmytPckrlf6TG_3g5dhbaVLkow8Tjhejc4BdnjKRJ2pQ5m9Fxq4HwdfAAKr8zI5LtKtiqnQ08Ol8dmiVfCN5w2JOMsAG-I7PapqeUmwEoG_JwH9r0vLk42e-HlXsuAfKxf8EN_60k00z5pLfT8gOvyvrGrAUpVW0q-iYsmoi8FJZ8FVvkEBRrcBdG8Huy1HDye7CYH8HxoVVpLlAK_dyCE4GAv42CGBQJrm3Ak0_bG2LG2stVMRymWLxUMaBhaWbzGi-y1_FbWHn26PA5T1FfBEjG6sa0qd2HxTkPA1xP9V4-MwddbEjJ2VeYNg3SSlsrBBr-LbCPmLVp3J_ZkbLmhZIRHGZW-hMeLPQ3cajLJazxhcF7Rk3F51GR1MJ0mHZX9j-X3P0xE7uv_kpMN9YJP-JsVCwsSOAi9HXoh3p9ei4PguJtKSdeFy61pXotZ_Z1G3IiBBNq900xioz79Rowb3gAQcG233-dUt8_JMSqKNWGNYZqdnbz7BUC3LSv7aOwQXq42ObyCp3poRW7WlFZDmINj7G8V8WgV4UuVOcoGwk40JtmM1JHHXmq5NeNbH-dHWSXfPCJr1Xe8qPqYcY3mIlgf_jPg8q1MH7X0zSHqFqhl4FggB70am02Yh6Jth0VsDQowuH1b0BWKFvUq2p11D3aNQBHFfFOJ1QjJQ5xL5PxBOGLew2fR2NFe1aIUYCqLOYnBS9loRCodS0GjRCEnos-IsNxGYicrRMBjP5p5nVIeVR6u4LhjdfzvVRDIt1SDOZYjL3GHslHZksQ7QN-_Ak0avwVi5pbgJXk8cyJYy1fDOIlq01XSj09zsaIlp016Dj5rq_bq9eoGXemieIpl7Zz0P9k-gmVnEvzBgk92KvAE-b0pTgbF2f8Sb9w9Z_s2NnVwTbTb2BKK2PtHqsuRDH68jWpB4Znmj4RDVY2Y54y5U_WSKDQdF6EtOhNSrxPp_a2fE1JD1s9v46ZxOEsmGsFoQ3d98oaoxa25XwW8QiJFOkJSUROjIWRDzou38C4QUbuhfAKkXgOTokq7KzSk9eK3AwT3iveiTr63QK3unX2n1S30Wr1eQKwENIZZIk-xMr6RdJU70KQKE5hVUlZu6z189k8rPiLrDXoK6zv80LNPH1zZ3bOXLJPWaowAcd8wUh5sFe871DhPvcdR8P6jiqmS4GKqRALcZRQKuUKG4YGnyW7NlZWJJWLeCckYLL1Si4WK84ftMJ7v3FPrug0pxaAU_AWJ3XZ_tIpyJDCuJdjZon0P96c3M0yI_5Rgwge4LstO_7GtYG2t0-I7v11yX2Shds3PTBsEFCdjHBiBUW5S0AlqteTRzZtDso2-G9_WRTC8R3NX7Mx9Lhin_pOKeQMUOwIZaVZEnfPF1iBJz2LzrPJX7OSXC3yatTy9EN9NEQqj6-y5w_I7U7nnTImS-yfDm2zTelttqmzSyUGWOsVtxrRNI7Lq7n6fzOXN-MR8bUOsZ20UEVQojrA8QowSXce6JOWU8ZhKzDP1at5pqQYayqoJak-AmESihW_MkKKdL1nuT6dsS91rrsYB4v_4muNPmMq-1gvgzo0tcyNWZKt5XUkaXr6CtZpARQZOAM1NUPTgK2jEHBcSlh_zmWjW6O6t9Ceiyd0jqXNk41BJEZhQ3lrpAYHMTKmY0CdyB8KqLx-vA-IyW--jP69vbkR-dg6c9lkZwjBUa_8AL4vAlSSA4P2gQqLRKAX9_lghMAKJKgIyXiFFM-OXEvziskKk-YFvkiX56VNG-1-2IbXaLZU-L2GmrCMj3tzxgQK93S3PMt8tZTbYzEvBwVEDmfMyViqSq8KJmkrWyAczAQD1ONVTOucHxe5uAetBAWTFMrWcZ4W9jFCwjHTB7bTj8iL-qb_RLVi9pDtlQ9w_59kybizFMED9cLleoS3wYy9qVeclo8azFGj9grUInXzjeFsElAHiULckzpKsup2cadduRI5weFnIwlDEc6JcfLuqnFdRL4Vny9PzpyRvQekLRm1iJ3hlI029zk7WIZHcGAfQAzWSPx3nOBP9Z2zv8VRhivK5ZLCIREyiUwByy0yzQQstDZ-MDxShtGWyzmfXj0nk1LFxuMY9ZwT2UO6F9rFpHsJ9OsjpM38X2vdi8H0BWk_tcfu_m40">Диаграмма контейнеров</a>

1. На данный момент обработка депозитных заявок хранится и обрабатывается внутри АБС. Но их команда разработки утверждает, что уже сейчас их БД перегружена. Новые заявки могут "добить" систему, потому обработку депозитов было решено выделить в отдельный сервис. Также выделение в отдельный сервис позволит в дальнейшем вести горизонтальное масштабирование.
2. Для новых сервисов используются уже знакомые команде разработки технологии: Java, PGSQL
3. Для очередей использована кафка, она вынесена в отдельный сервис.
4. АБС используется только как источник данных о ставках, кредитных рисках и проч. Такие чтения не должны нагрузить базу слишком сильно, так как они эффектинов кешируются
5. Для дальнейшего расширения всей системы в отдельный сервис также вынесена функциональность отправки уведомлений

### <a name="_bjrr7veeh80c"></a>**Альтернативы**
1. Не выносить отдельно микросервис, а вместо этого вертикально масштабировать АБС. Отказались из-за сложности и дороговизны дальнейшего вертикального роста
2. Использовать другие технологии. Поскольку команда уже работала с Java и с PgSQL, было решено выбрать именно их

**Недостатки, ограничения, риски**

1. Добавление новых сервисов влечёт за собой удорожание (и усложнение) поддержки инфраструктуры. Ввиду отсутствия в банке DevOps команды, команде разработки придётся развивать новые компетенции
2. При отсутствии репликации приложений на несколько ЦОД, гарантировать 9999 доступности не выйдет. Нужны репликации (тоже удорожание)


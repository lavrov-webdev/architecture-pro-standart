### <a name="_b7urdng99y53"></a>**Название задачи:** Передача ставок в кол-центр (внутренний и партнерский)
### <a name="_hjk0fkfyohdk"></a>**Автор:** Дмитрий Лавров
### <a name="_uanumrh8zrui"></a>**Дата:** 28.12.2025
### <a name="_3bfxc9a45514"></a>**Функциональные требования**

|**№**|**Действующие лица или системы**|**Use Case**|**Описание**|
| :-: | :- | :- | :- |
| 1 | Оператор кол-центра банка | Получение актуальных ставок | Оператор через интерфейс системы кол-центра запрашивает актуальные ставки для консультации клиента |
| 2 | Система кол-центра банка | Интеграция по API | Система кол-центра запрашивает данные о ставках из микросервиса депозитов по REST API |
| 3 | Партнерский кол-центр | Получение файла со ставками | Внешняя система партнера забирает файл с актуальными ставками с SFTP-сервера банка |
| 4 | Микросервис депозитов | Экспорт данных в файл | Микросервис по расписанию (раз в сутки) генерирует файл со ставками и загружает его на SFTP |

### <a name="_u8xz25hbrgql"></a>**Нефункциональные требования**

|**№**|**Требование**|
| :-: | :- |
| 1 | **Reliability:** Файл для партнерского кол-центра должен формироваться и выгружаться ежедневно без сбоев. |
| 2 | **Security:** Передача файла через SFTP должна быть защищена ключами/паролями. Доступ к API микросервиса депозитов должен быть ограничен только сетью банка. |
| 3 | **Supportability:** Использование стандартных протоколов (REST, SFTP) для минимизации затрат на поддержку. |
| 4 | **Performance:** Время ответа API для внутреннего кол-центра не должно превышать 200 мс. |

### <a name="_qmphm5d6rvi3"></a>**Решение**

Для реализации задачи предлагается:
1.  **Внутренний кол-центр**: Поскольку система кол-центра (Java Spring Boot) находится в контуре банка, она будет обращаться напрямую к `Микросервису депозитов` через REST API. Это обеспечит получение данных в режиме реального времени.
2.  **Партнерский кол-центр**: Так как партнер не может делать API-вызовы, на стороне банка реализуется джоба (в рамках микросервиса депозитов или отдельного сервиса интеграции), которая раз в сутки выгружает актуальные ставки из БД депозитов в CSV/Excel файл и отправляет его на выделенный SFTP-сервер.

<a href="www.plantuml.com/plantuml/png/dPJHQjDG7CRl-nJ7NKrmpOrNNWtAHC5XQJky76aRN35DItAAywvhHOG91Hae8efla7MBYurDN-5_Ni4dyViuBhGp3950atDo_h_lEz__DBkHTaCzwlkLExsWuu-wdZhIUXWzS9pGVLbztjD7e_OeyiBE8D1UeAkTGTyP-cx0cfr8T_rUswdTtwbpwc3_YTDt8-s5c3giiU9OLuUaLtHF-vwICqabbWipnkzFNB6IXUIoD1D9P65ES8_Lh_6PaezsqgurRoGrCsLE95TsaSnHI4Qgv58oCxEWR0TB4vQYB9TvfLBtmcWGRFTW9WnS_-dG2rqz2E-fBVaYAqc81p0tOoNd82x9tUBhRv8JOwOGMCBteaGYNY-wUoqsHAQ15zwgjSBZ68EbdIvNlB4C-wU32ydBh42_qdo5-FlRRJTuOHyjDcLeaZ3mcxlyJ1s61JYTpBcOcIRGpkKAmmcJLCAaQGxwgIHAvX2UKfeMS74Ia4BBdCAHTL74NwkL6BezLHJK6ljC8cDwvZNpOs7H-5pEePl1sNT9OOkLALzSOP0JmmqKPWxtZlLrYqhybBVclN3q5WPd9ATuA8pmT587LsnFQGdkdrlOyFoIqxePu2VAGMEANRy3EcLVW9yGcabgYTmrpJ_pskhWCTX0_tqsYoJ-7xnfcgJD0_X1ObbnVmZGDeX4t1Pc0dnCCN1F9Ld_TwUKQEmrMywZLglU_ED_ZRnf_IlZXRzBiNZq9vOVafL_DSXkFcpLGTtrWYw-KRy1">Диаграмма конекста</a>  
<a href="www.plantuml.com/plantuml/png/XLJDJlD65DtdAQPP1Qc9DrrrHQ6W5j4IC5r7ZZCDhXpRiYSqjAgKXD8VqHOL8RMBIWYfLRSXO2LV0k4Lng_mFSbtxZKoJepqWUICxzmvvznxptWzKbQekXstz87ZsMwt9SMHKa7qiM64rhUrjgEEkirk94FRzvJqLCtsEqRWMXwTgKQgvJfDO_EZQfr2NtsnQtIiICaGeSQctmbyZyu4X5zIZdAbq5TwgaVwBkdZ-O3_aT0plS3Y2Sz77Ul7P8ZLMBpjNmdzDx_6QNxoavuc5o8P83JIOsJDIgLD2BCSJuQD3R_hjQpmfDAIWHyvgj69FXHb_Gy8PpY-I0OwnkyO80EXxtNCb1EyCc5vJNnV4lZBX5T2IyceOGKES0veBJwfVrx6Ync4ZjSM6xwl10a8VTUL8UteQr34G5zaCkV91OY78laTzTqpwPJAIiv91NO5nR0uJNwc-hb8d9mXvLIFiF4Rqi-JiwNAosihOcKly4FL-CPlGiQsWrvlSKJi-CsyPalPHy8G-rqC_ZkM_2_4zlK3UFiWPAa_WkQDdeDHBrvePtWYJV3m9aAFiGNLGsnCMK-nUR3EiMFBh85c-fuJb8leFz6P2RaW6LJr76NU8G3MbF4MEj6rrqHb_9aTFcrcFcWrKspuwQemTMpL_KYrGsdkxxA8_vZiaJ8m85wY_JeMAwp96JX_o3cmudZmlcUv3Tk6Qm82ko6tiOKpgy-hC3Bxd8Y8SiSwjaJEKopZ4Xcdd1EpWWks_llWXBvbnT07TI_IegzLmCEG8RL--x0ke8tl0ps9SI-Gdcb-9cXpkH5w3jfVTPpvWZgNcNVC0_k5EtP6NXx1HqCEzYaHEioJICbEOwkdAW5i1q7KeeYZQQqCyNgLAuZSiLtPjkmJaUAosB_O85EMdBSm_48JPmS1-8cWdyVx1vIL3gHRd5l-uZFoK_e1MRw1PEejyz3OCVU-11GXvGwk-bzVmaGJRaYMcqzOTkl_L3xtFYwGab5JvVbBNoIyNlwgw3XdPp9l0M7P95pu7NyJ9kIdhALOLcfsT6pKUcxKMoi_6oe5B0wuW7j3Q50rHKcZL5aEEmUtBhrMj-E-0m00">Диаграмма компонентов</a>


### <a name="_bjrr7veeh80c"></a>**Альтернативы**
1. Прямой доступ кол-центра к АБС: Отклонено, так как это увеличит нагрузку на и так перегруженную АБС.
2. Рассылка ставок по Email: Отклонено, так как это небезопасно и сложно автоматизировать на стороне получателя.

**Недостатки, ограничения, риски**
1. Риск рассинхронизации: Партнерский кол-центр получает данные раз в сутки, поэтому в течение дня ставки могут измениться (хотя по условиям они обновляются ежедневно).
2. Зависимость от SFTP: Если SFTP-сервер будет недоступен, партнер не получит актуальные данные.


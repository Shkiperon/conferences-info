# OpenSIPS 3.6 информация по релизу

[Обзор разработчиков по изменениям](https://www.opensips.org/About/Version-Overview-3-6-0)

[Список нововведений в релизе](https://www.opensips.org/About/Version-3-6-0)

---

# Доклады с OpenSIPS Summit 2025

[Видео со ссылкой на тайм-код](https://www.youtube.com/live/BimugFuwwTk?t=370s) и [презентация](https://docs.google.com/presentation/d/1AREQOOWoVr7Nnb9deHKOl3iW2BTgTqUVAmbvVkxxT9Q) доклада по обновлениям OpenSIPS

[Видео со ссылкой на тайм-код](https://www.youtube.com/live/BimugFuwwTk?t=8575s) и [презентация](https://opensips.org/events/Summit-2025Amsterdam/assets/presentations/OpenSIPS_Summit_2025_Sandro_Gauci_OpenSIPS_Configuration_Security.pdf) доклада с обсуждением вопросов безопасности инсталяций OpenSIPS

[Видео со ссылкой на тайм-код](https://www.youtube.com/live/BimugFuwwTk?t=10660s) и [презентация](https://docs.google.com/presentation/d/1QT7PeQpw65owolumZmGyVP-y5jtnbWH_AuomOzkZrY4) доклада по статусу проектов OpenSIPS Community Edition

[Видео со ссылкой на тайм-код](https://www.youtube.com/live/lN96vOjhhhI?t=26100s) и [презентация](https://docs.google.com/presentation/d/1lsvorh_5U42vIx-vuTOGnsPgYwZV4LUXr7AKkgD1FRE/) доклада по возможностям функций структурированной работы с SDP параметрами

[Видео со ссылкой на тайм-код](https://www.youtube.com/live/lN96vOjhhhI?t=27605s) и [презентация](https://opensips.org/events/Summit-2025Amsterdam/assets/presentations/OpenSIPS_Summit_2025_Norman_Brandinger_Networking_Enhacements_for_3_6.pdf) доклада описывающим улучшения dispatcher-а и появившихся способов оптимизации работы с базами данных и RtpEngine

---

# Документация по новым модулям и core-функционалу

## Core-переменная $sdp

[Статья в блоге](https://blog.opensips.org/2025/05/13/sip-sockets-management-at-runtime-in-opensips-3-6/)

## Core-переменная $msg и связанные с его появлением обновления модуля tm

[Статья в блоге](https://blog.opensips.org/2025/05/19/unified-branches-or-sip-branches-before-and-after-sip-relaying/)

## cachedb_dynamodb

[Документация модуля](https://opensips.org/docs/modules/3.6.x/cachedb_dynamodb)

## config

[Документация модуля](https://opensips.org/docs/modules/3.6.x/config)

## event_sqs

[Документация модуля](https://opensips.org/docs/modules/3.6.x/event_sqs)

## janus

[Документация модуля](https://opensips.org/docs/modules/3.6.x/janus)

## rtp.io

[Документация модуля](https://opensips.org/docs/modules/3.6.x/rtp.io)

## sockets_mgm

[Документация модуля](https://opensips.org/docs/modules/3.6.x/sockets_mgm)

[Статья в блоге](https://blog.opensips.org/2025/05/13/sip-sockets-management-at-runtime-in-opensips-3-6/)

## trie

[Документация модуля](https://opensips.org/docs/modules/3.6.x/trie)

## example

[Документация модуля](https://opensips.org/docs/modules/3.6.x/example)

---

# Обновления по ранее существовавшим модулям

## aka_av_diameter

Новый параметр модуля [server_uri](https://opensips.org/docs/modules/3.6.x/aka_av_diameter.html#param_server_uri)

## auth_aka

Добавлена поддержка SIP Digest авторизации с алгоритмом MD5

## b2b_entities

У функции [ua_session_server_init()](https://opensips.org/docs/modules/3.6.x/b2b_entities.html#func_ua_session_server_init) добавился параметр для дополнительной информации, которую можно поймать в событии [E_UA_SESSION](https://opensips.org/docs/modules/3.6.x/b2b_entities.html#event_E_UA_SESSION)

## cachedb_cassandra

Добавлена возможность авторизации подключения к БД

## cachedb_couchbase

Добавлена поддержка API v3, а поддержка API v2.3 прекращена

## cachedb_redis

Добавлена поддержка RedisJSON и RedisSearch функционала для реализации кластеризации контактов, которая раньше была доступна только с MongoDB и Cassandra. Также добавлена первичная поддержка MOVED

## clusterer

У функции [cluster_broadcast_req()](https://opensips.org/docs/modules/3.6.x/clusterer.html#func_cluster_broadcast_req) добавлена возможность отправлять запросы в том числе на себя как ноду, а не только на соседей

## db_mysql

Добавлена возможность подключения через unix-сокеты, а также конфигурировать TLS-опции подключения

## db_sqlite

Новые параметры модуля [busy_timeout](https://opensips.org/html/docs/modules/3.6.x/db_sqlite.html#param_busy_timeout) и [exec_pragma](https://opensips.org/html/docs/modules/3.6.x/db_sqlite.html#param_exec_pragma)

## dialog

- Имя для переменной $dlg_val теперь может быть задано через переменную
- Добавлены функция скрипта [dlg_inc_seq()](https://opensips.org/docs/modules/3.6.x/dialog.html#func_dlg_inc_cseq)
- Продублированы в MI часть функции [set_dlg_profile()](https://opensips.org/docs/modules/3.6.x/dialog.html#set_dlg_profile_mi) и [unset_dlg_profile()](https://opensips.org/docs/modules/3.6.x/dialog.html#unset_dlg_profile_mi)

## dispatcher

Конфигурационная опция ping_sock теперь доступна для каждой партиции в отдельности.

## domain

Добавлена поддержка субдоменов

## dns_cache

Добавлен параметр модуля позволяющий задать пороговое значение DNS TTL [min_ttl](https://opensips.org/html/docs/modules/3.6.x/dns_cache.html#param_min_ttl), меньше которого срабатывает кэширование.

## event_ﬂatstore

- Добавлены параметры модуля для настройки ротации файлов [rotate_period](https://opensips.org/docs/modules/3.6.x/event_flatstore.html#param_rotate_period), [rotate_count](https://opensips.org/docs/modules/3.6.x/event_flatstore.html#param_rotate_count) и [rotate_size](https://opensips.org/docs/modules/3.6.x/event_flatstore.html#param_rotate_size)
- Добавлен параметр модуля [escape_delimiter](https://opensips.org/docs/modules/3.6.x/event_flatstore.html#param_escape_delimiter) для подмены разделителя `delimiter` в полях данных
- Добавлен параметр модуля [suffix](https://opensips.org/docs/modules/3.6.x/event_flatstore.html#param_suffix) для указания суффикса файлов
- Добавлено событие [E_FLATSTORE_ROTATION](https://opensips.org/docs/modules/3.6.x/event_flatstore.html#event_E_FLATSTORE_ROTATION) срабатывающее при ротации файлов

## fraud_detection

В события модуля пробрасывается profile id

## httpd

Новый параметр модуля [receive_buf_size](https://opensips.org/docs/modules/3.6.x/httpd.html#param_receive_buf_size)

## json

- Новый параметр модуля [enable_long_quoting](https://opensips.org/docs/modules/3.6.x/json.html#param_enable_long_quoting) для поддержки 64-битных чисел
- Новая функция [json_merge()](https://opensips.org/docs/modules/3.6.x/json.html#func_json_merge) для слияния 2 json-ов

## media_exchange

У функций `media_fork_*()` добавлен параметр `instance` для запуска разных потоков и раздельного управления ими

## mqueue

MI функция `mq_fetch` теперь опционально принимает параметр `limit` для получения больше одной пары "ключ-значение"

## permissions

- Убран лимит в 128 подсетей
- Улучшения производительности в поиске
- Обратная совместимость входа/выхода MI функций

## prometheus

- Новая функция [prometheus_declare_stat()](https://opensips.org/docs/modules/3.6.x/prometheus#func_prometheus_declare_stat)
- Новая функция [prometheus_push_stat()](https://opensips.org/docs/modules/3.6.x/prometheus#func_prometheus_push_stat)

## proto_hep

Новые параметры модуля для управления взаимодействием с HEP сервером [hep_retry_cooldown](https://opensips.org/docs/modules/3.6.x/proto_hep.html#param_hep_retry_cooldown) и [hep_max_retries](https://opensips.org/docs/modules/3.6.x/proto_hep.html#param_hep_max_retries)

## ratelimit

- Новая функция [rl_values()](https://opensips.org/docs/modules/3.6.x/ratelimit#func_rl_values)
- Оптимизация механизма репликации

## registrar

Переделано взаимодействие с [attr_avp](https://opensips.org/html/docs/modules/3.6.x/registrar.html#param_attr_avp) для `save()` и `lookup()` функций

## rtp_relay

Добавлена возможность выполнения отдельных route-ов при offer, answer и delete операциях

## rtpengine

- Добавлена поддержка `async()` для `rtpengine_offer()`, `rtpengine_answer()` и `rtpengine_delete()`
- Параметр `sock_var` стало возможно использовать как входной
- Функция `rtpengine_stop_media()` теперь может в доп.параметре возвращать позицию проигрывания
- Новый параметр модуля [ping_enabled](https://opensips.org/docs/modules/3.6.x/rtpengine#param_rtpengine_ping_enabled)
- Новый параметр модуля [extra_failover_error](https://opensips.org/docs/modules/3.6.x/rtpengine#param_extra_failover_error)
- Новая функция [rtpengine_pause_recording()](https://opensips.org/docs/modules/3.6.x/rtpengine#func_rtpengine_pause_recording)
- В MI функции [rtpengine_enable](https://opensips.org/docs/modules/3.6.x/rtpengine#mi_rtpengine_enable) добавлена опция включения пробинга
- В событии [E_RTPENGINE_STATUS](https://opensips.org/docs/modules/3.6.x/rtpengine.html#event_E_RTPENGINE_STATUS) добавлен параметр `set`

## rtpproxy

В MI функции [rtpproxy_enable](https://opensips.org/docs/modules/3.6.x/rtpproxy#mi_rtpproxy_enable) добавлена опция включения пробинга

## siprec

- Новые события модуля [E_SIPREC_START](https://opensips.org/docs/modules/3.6.x/siprec#event_E_SIPREC_START) и [E_SIPREC_STOP](https://opensips.org/docs/modules/3.6.x/siprec#event_E_SIPREC_STOP)
- Новая функция [siprec_send_indialog()](https://opensips.org/docs/modules/3.6.x/siprec#func_siprec_send_indialog) для отправки SRS сообщений на сервер из скрипта
- В функциях добавлен доп.параметр `instance` для запуска и управления несколькими потоками записи в SRS сервер

## sql_cacher

Новая функция [sql_cache_dump](https://opensips.org/docs/modules/3.6.x/sql_cacher.html#func_sql_cache_dump)

## stir_shaken

Улучшена детализация по SIP ошибкам

## tm

- Новый набор переменных `$tm.branch.*` для взаимодействия с бранчами
- Новая функция [t_get_branch_idx_by_attr()](https://opensips.org/html/docs/modules/3.6.x/tm.html#func_t_get_branch_idx_by_attr) для поиска индекса в других бранчах транзакции
- В onreply раутах добавлена поддержка `async()`

## topology_hiding

В функции [topology_hiding](https://opensips.org/docs/modules/3.6.x/topology_hiding#func_topology_hiding) добавлена возможность явно задать username в контакте звоныщего, вызываемого или обоих сразу

## uac_registrant

В MI функции [reg_list](https://opensips.org/docs/modules/3.6.x/uac_registrant#mi_reg_list) добавлена информация о сокете в выводе

## uuid

Добавлена поддержка генерации UUIDv7

---

# Ссылки на миграционные заметки и коммиты на GitHub

[Заметки разработчиков по миграции с версии 3.5 на 3.6](https://www.opensips.org/Documentation/Migration-3-5-0-to-3-6-0)

[Коммиты на момент релиза](https://github.com/OpenSIPS/opensips/commits/3.6.0)

---

# Дополнительные материалы

[Обновленная инструкция по траблшутингу скриптов OpenSIPS](https://blog.opensips.org/2025/03/20/troubleshooting-the-opensips-routing-logic/)

## Ссылки на pull request-ы

- [#3457](https://github.com/OpenSIPS/opensips/pull/3457)
- [#3678](https://github.com/OpenSIPS/opensips/pull/3678)

## Ссылки на issue

- [#3542](https://github.com/OpenSIPS/opensips/issues/3542)
- [#3558](https://github.com/OpenSIPS/opensips/issues/3558)
- [#3562](https://github.com/OpenSIPS/opensips/issues/3562)
- [#3679](https://github.com/OpenSIPS/opensips/issues/3679)


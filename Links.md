# OpenSIPS 4.0 информация по релизу

[Обзор разработчиков по изменениям](https://opensips.org/About/Version-Overview-4-0-0)

[Список нововведений в релизе](https://www.opensips.org/About/Version-4-0-0)

---

# Доклады с OpenSIPS Summit 2026

[Видео со ссылкой на тайм-код](https://www.youtube.com/watch?v=o2ePLC7r23Y&t=714s) и [презентация](https://docs.google.com/presentation/d/1A-iH-olDdyqIrocJrvgkddZzt5X_oUhRtqFCGNLX4kk) доклада по ключевым обновлениям OpenSIPS 4.0

[Видео со ссылкой на тайм-код](https://www.youtube.com/watch?v=o2ePLC7r23Y&t=2729s) и [презентация](https://docs.google.com/presentation/d/1c-Qhe6P6yG9WdF2cwHdLxsHZG0R6SwbTiqgw9VxmbTs) доклада с описанием технических обновлений OpenSIPS 4.0 ч.1

[Видео со ссылкой на тайм-код](https://www.youtube.com/watch?v=o2ePLC7r23Y&t=4462s) и [презентация](https://docs.google.com/presentation/d/1Tns6VgWclhwdqabnIisWDTtgvO7Fw-Y6LOBJi4lV0G4) доклада с описанием технических обновлений OpenSIPS 4.0 ч.2

[Видео со ссылкой на тайм-код](https://www.youtube.com/watch?v=o2ePLC7r23Y&t=12593s) и [презентация](https://summit.opensips.org/assets/presentations/OpenSIPS_Summit_2026_Vlad_Paiu_OpenSIPS_Opentelemetry.pdf) доклада про использование OTLP

[Видео со ссылкой на тайм-код](https://www.youtube.com/watch?v=o2ePLC7r23Y&t=19953s) и [презентация](https://summit.opensips.org/assets/presentations/OpenSIPS_Summit_2026_Alex_Goulis_A_Co-Pilot_for_OpenSIPS_Operators.pdf) доклада про OpenSIPS MCP

[Видео со ссылкой на тайм-код](https://www.youtube.com/watch?v=o2ePLC7r23Y&t=9097s) и [презентация](https://summit.opensips.org/assets/presentations/OpenSIPS_Summit_2026_Flavio_Goncalves_Troubleshooting_SIP_like_a_PRO.pdf) доклада об отладках с применением ИИ

[Видео со ссылкой на тайм-код](https://www.youtube.com/watch?v=CsGf0fudVXE&t=2868s) и [презентация](https://summit.opensips.org/assets/presentations/OpenSIPS_Summit_2026_Nuno_Ferreira_Lightweight_Powerful_Testing_with_BATS.pdf) доклада про Bash автотечстирование OpenSIPS-а

[Видео со ссылкой на тайм-код](https://www.youtube.com/watch?v=o2ePLC7r23Y&t=10940s) и [презентация](https://summit.opensips.org/assets/presentations/OpenSIPS_Summit_2026_Giovanni_Maruzzelli_and_Rocco_Manz_Statistics_and_Visualizations_for_OpenSIPS_traffic.pdf) доклада о мониторинге аномалий с использованием PromQL

[Видео со ссылкой на тайм-код](https://www.youtube.com/watch?v=CsGf0fudVXE&t=25972s) и [презентация](https://summit.opensips.org/assets/presentations/OpenSIPS_Summit_2026_Pete_Kelly_Continuous_Delivery_for_SIP_Infrastructure-Running_OpenSIPS_Like_Real_Software.pdf) доклада о CI/CD для OpenSIPS

[Видео со ссылкой на тайм-код](https://www.youtube.com/watch?v=CsGf0fudVXE&t=24427s) и [презентация](https://summit.opensips.org/assets/presentations/OpenSIPS_Summit_2026_Sagar_Malam_6G_Signalling_Infrastructure_Using_OpenSIPS.pdf) доклада о 6G сетях на базе OpenSIPS

---

# Документация по новым модулям и core-функционалу

## Core-переменная $proxy_protocol

[Статья в блоге](https://blog.opensips.org/2026/02/24/proxy-protocol-support-in-opensips-4-0/)  
[Документация](https://docs.opensips.org/manual/4-0/script-corevar/#proxy_protocol)  

## Core-поддержка bond-сокетов

[Статья в блоге](https://blog.opensips.org/2026/03/11/bond-sockets-in-opensips-4-0/) (есть ошибки по тексту)  
[Документация](https://docs.opensips.org/manual/4-0/script-coreparameters/#socket_bond)  

## auth_web3

[Документация модуля](https://docs.opensips.org/modules/4-0/auth_web3/)  

## opentelemetry

[Документация модуля](https://docs.opensips.org/modules/4-0/opentelemetry/)  

---

# Обновления по ранее существовавшим модулям

## auth_jwt

Новая функция [extract_pub_key_from_exp_mod()](https://docs.opensips.org/modules/4-0/auth_jwt/#func_extract_pub_key_from_exp_mod) считывает показатель степени и модуль RSA в кодировке base64url и преобразует их в открытый ключ в формате PEM

## auth_db

Изменено значение по умолчанию use_domain на true (включено)

## aaa_diameter

Новый параметр [max_json_log_size](https://docs.opensips.org/modules/4-0/aaa_diameter/#param_max_json_log_size) можно использовать для увеличения размера выводимых JSON в случае ошибок

## b2b_logic

- Добавлена новая переменная [$b2b_logic.peer](https://docs.opensips.org/modules/4-0/b2b_logic/#pv_b2b_logic_peer), которая возвращает одноранговый узел для заданного ключа b2b_logic в формате callid;from-tag;to-tag
- Добавлен новый параметр [custom_contact_header_params](https://docs.opensips.org/modules/4-0/b2b_logic/#param_custom_contact_header_params), позволяющий передавать контактные данные с одной стороны на другую
- Функция [b2b_init_request](https://docs.opensips.org/modules/4-0/b2b_logic/#func_b2b_init_request) получает новый флаг pass-legs-upstream, который позволяет сценарию передавать вышестоящему звену разные теги для каждого нижестоящего звена. Это же поведение можно настроить более детально, передав флаг pass-legs-upstream в функцию b2b_client_new()
- Функция [b2b_bridge](https://docs.opensips.org/modules/4-0/b2b_logic/#func_b2b_bridge) теперь может принимать новый параметр propagate-avps, который указывает модулю на необходимость копирования AVP через мосты
- Функция [b2b_bridge](https://docs.opensips.org/modules/4-0/b2b_logic/#func_b2b_bridge) теперь может получать новый флаг max-duration, который может переопределить значение параметра модуля max_duration по умолчанию

## cachedb_redis

- Добавлена поддержка Hash тегов (не путать с типом данных) Redis Cluster за счет обнаружения последовательностей "{...}" в ключах Redis и перенаправления запроса на соответствующий узел Redis
- Добавлена поддержка ответов и запросов Redis Cluster ASK и ASKING соответственно, для перенаправления запроса на нужный узел, на котором хранится ключ
- Добавлена поддержка аутентификации по username:password
- Добавлена поддержка TCP keepalive для соединений Redis (новый modparam [redis_keepalive](https://docs.opensips.org/modules/4-0/cachedb_redis/#param_redis_keepalive))
- Добавлена поддержка автоматической настройки при изменении топологии Redis Cluster с помощью команд Redis "CLUSTER SHARDS" (добавлена) и "CLUSTER NODES"
- Добавлены 4 счетчика статистики о запросах в Redis. См. [документацию](https://docs.opensips.org/modules/4-0/cachedb_redis/#exported_statistics)
- Добавлены 3 MI-функции для работы с Redis Cluster: [redis_cluster_info](https://docs.opensips.org/modules/4-0/cachedb_redis/#mi_redis_cluster_info), [redis_cluster_refresh](https://docs.opensips.org/modules/4-0/cachedb_redis/#mi_redis_cluster_refresh) и [redis_ping_nodes](https://docs.opensips.org/modules/4-0/cachedb_redis/#mi_redis_ping_nodes)
- Добавлена поддержка подключения к Redis через UNIX-сокет (Redis Cluster в таком варианте не поддерживается). См. обновленное описание [cachedb_url](https://docs.opensips.org/modules/4-0/cachedb_redis/#param_cachedb_url)

## callops

Функции [callops:hold](https://docs.opensips.org/modules/4-0/callops/#mi_hold) и [callops:unhold](https://docs.opensips.org/modules/4-0/callops/#mi_unhold) были дополнены еще двумя параметрами: leg (позволяет указать, какой вызов нужно поставить на удержание) и headers (можно использовать для добавления дополнительных заголовков в исходящий Re-INVITE)

## carrierroute

Дефолтное значение параметра [use_domain](https://docs.opensips.org/modules/4-0/carrierroute/#param_use_domain) изменено на true

## clusterer

- Добавлен механизм межкластерной репликации данных под названием «репликация через кластерный мост». Идея состоит в том, чтобы избежать полносвязной репликации в конфигурациях с несколькими центрами обработки данных и большим количеством узлов кластеризации, а значит, и большим количеством каналов WAN. Первым модулем, использующим репликацию через кластерный мост, стал ratelimit
- Добавилась таблица для определения мостов репликации между кластерами под названием clusterer_bridge. Дополнительную информацию о мостовой репликации см. в [посте](https://blog.opensips.org/2025/10/28/scaling-geo-distributed-opensips-clusters-with-bridge-replication/)

## cpl_c

Дефолтное значение параметра [use_domain](https://docs.opensips.org/modules/4-0/cpl_c/#param_use_domain) изменено на true

## dialog

- Переделаны флаги для функции [create_dialog()](https://docs.opensips.org/modules/4-0/dialog/#func_create_dialog). Обратной совместимости или списка переименований в документации нет, поэтому по хорошему надо сравнивать описание флагов в старой и новой версии при миграции
- Добавлена поддержка PRACK "режим manual". Для него добавлена поддержка генерации PRACK-запросов на этапах early-dialog с помощью dlg_send_sequential(). Функция включает в себя необходимую специальную обработку для извлечения правильного тега To и другой необходимой информации для PRACK, учитывая, что диалог еще не установлен, но мы все равно пытаемся отправить mid-dialog запрос
- Добавлена поддержка PRACK "режим auto". Для него добавлен флаг "auto-prack" в функцию [create_dialog()](https://docs.opensips.org/modules/4-0/dialog/#func_create_dialog), который при необходимости будет полностью обрабатывать 100rel и/или PRACK только на соответствующем участке, в обоих направлениях
- Функция [load_dialog_ctx()](https://docs.opensips.org/modules/4-0/dialog/#func_load_dialog_ctx) дополнена новым параметром `active_only`, который позволяет фильтровать только активные диалоги — то есть те, которые не удалены и состояние которых ниже 5

## event_routing

Добавлена новая функция [wait_for_event()](https://docs.opensips.org/modules/4-0/event_routing/#func_wait_for_event), которую можно использовать для синхронного ожидания срабатывания определенного события

## group

Дефолтное значение параметра [use_domain](https://docs.opensips.org/modules/4-0/group/#param_use_domain) изменено на true

## httpd

Добавлена поддержка опциональной базовой HTTP-аутентификации (одна пара логина и пароля)

## janus

Добавлена поддержка фрагментированных пакетов WebRTC

## json

добавлена новая переменная [$json_compact_noescape](https://docs.opensips.org/modules/4-0/json/#pv_json_compact_noescape)

## mi_datagram

Добавлен новый параметр socket_buf_size, который можно использовать для настройки размера буфера датаграмм. Это может быть полезно при работе с Unix Datagram Sockets, где размер буфера не ограничен размером UDP

## mid_registrar

Добавлен параметр allow_dup_cseq для улучшения совместимости со стеками SIP, которые выполняют re-REGISTER с одинаковым Call-ID и CSeq

## nathelper

- В функцию [fix_nated_contact()](https://docs.opensips.org/modules/4-0/nathelper/#func_fix_nated_contact) добавлен новый параметр для флагов. На данный момент поддерживается только один флаг `preserve-uri` для добавления параметра `org` в Contact URI, содержащий Base64 оригинального host:port
- Добавлена новая функция [restore_nated_ruri()](https://docs.opensips.org/modules/4-0/nathelper/#func_restore_nated_ruri), с помощью которой можно восстановить в R-URI значения host:port, сохраненные с помощью флага `preserve-uri`

## presence_callinfo

- Добавлена поддержка Shared Call Appearance для входящих, в соответствии со [cпецификациями BroadWorks](https://pubhub.devnetcloud.com/media/broadsoft-docs/docs/pdf/BW-SharedCallAppearanceInterfaceSpec-R230.pdf) (см. стр. 55/110 для описания SIP-потока). Модуль уже поддерживал отображение SCA при исходящих вызовах, поэтому это дополнение делает реализацию еще более совместимой с SCA-совместимыми SIP-телефонами
- Несколько исправлений/улучшений для существующей реализации исходящего SCA, таких как поддержка анонсирование `held` во время удержания звонка

## proto_tcp

Новая функция [tcp_close_conn()](https://docs.opensips.org/modules/4-0/proto_tcp/#tcp_close_conn_ipport) для закрытия заданного TCP-соединения по паре IP:port или по ID подключения

## rate_cacher

Теперь можно добавлять несколько тарифных планов для операторов связи, сохраняя обратную совместимость

## ratelimit

- Добавлена поддержка оптимизированной репликации через каналы clusterer с использованием репликации через мост. Подробнее о репликации через мост см. в [посте](https://blog.opensips.org/2025/10/28/scaling-geo-distributed-opensips-clusters-with-bridge-replication/)
- Добавлены новые параметры для поддержки репликации через мост: [bridge_replication](https://docs.opensips.org/modules/4-0/ratelimit/#param_bridge_replication), [bridge_repl_timer_interval](https://docs.opensips.org/modules/4-0/ratelimit/#param_bridge_repl_timer_interval) и [bridge_repl_timer_expire](https://docs.opensips.org/modules/4-0/ratelimit/#param_bridge_repl_timer_expire)

## registrar

Новый параметр [allow_dup_cseq](https://docs.opensips.org/modules/4-0/registrar/#param_allow_dup_cseq) для улучшения совместимости со стеками SIP, которые выполняют re-REGISTER с одинаковым Call-ID и CSeq

## rtpengine

Во флагах добавлена поддержка списков и слолварей (например, через применение $json)

## rtpproxy

Функции rtpproxy_offer и rtpproxy_answer теперь могут принимать дополнительный параметр, указывающий на интерфейс, который будет использоваться для ноги вызова

## sqlops

Дефолтное значение параметра [use_domain](https://docs.opensips.org/modules/4-0/sqlops/#param_use_domain) изменено на true

## stir_shaken

Криптографическая библиотека SSL по умолчанию: WolfSSL, но поддержка OpenSSL сохраняется. Чтобы выполнить сборку с использованием OpenSSL, надо определить переменную STIR_SHAKEN_OPENSSL=true в Makefile, либо добавить `DEFS += -DSTIR_SHAKEN_OPENSSL` в Makefile.conf.  

Личное примечание: с учетом переработки TCP/TLS движка - странное решение, так как OpenSSL должен корректнее работать в новой парадигме (она для него родная)

## tls_mgm

Добавлена поддержка zero-сертификатов при работе в качестве TLS-клиента. Таким образом, параметры домена certificate и private_key теперь необязательны при настройке клиентских (и только клиентских) доменов. Работает как с OpenSSL, так и с WolfSSL. Эта функция является частью поддержки предстоящего удаления EKU аутентификации клиента из общедоступных TLS-сертификатов (подробнее в [статье](https://knowledge.digicert.com/alerts/sunsetting-client-authentication-eku-from-digicert-public-tls-certificates))

## tls_wolfssl

Добавлен новый параметр [try_use_ktls](https://docs.opensips.org/modules/4-0/tls_wolfssl/#param_try_use_ktls), упрощающий использование функций KernelTLS в WolfSSL

## tm

Модуль больше не ограничен фиксированным количеством бранчей, теперь они добавляются в звонок батчами динамически.  

Личное примечание: не совсем так - новый лимит 256 бранчей, но теперь аллокация под бранчи выполняется динамически на то число бранчей, которые нужны звонку

## topology_hiding

Добавлен новый параметр [th_callid_loop_protection](https://docs.opensips.org/modules/4-0/topology_hiding/#param_th_callid_loop_protection), который позволяет объединять в цепочку несколько OpenSIPS выполняющих сокрытие топологии

## uac_registrant

- Теперь модуль может работать с динамическими регистрантами, то есть их можно добавлять и удалять во время выполнения с помощью команд MI. См. MI-функции [uac_registrant:upsert](https://docs.opensips.org/modules/4-0/uac_registrant/#mi_upsert) и [uac_registrant:delete](https://docs.opensips.org/modules/4-0/uac_registrant/#mi_delete)
- Добавлены [события](https://docs.opensips.org/modules/4-0/uac_registrant/#exported_events) для информирования об изменениях в регистрации и аутентификации регистранта
- Для каждого зарегистрированного пользователя предусмотрены отчеты (см. [Exported status/reports identifiers](https://docs.opensips.org/modules/4-0/uac_registrant/#exported_status_report_identifiers)), в которых хранится история событий по каждому из них

## userblacklist

Дефолтное значение параметра [use_domain](https://docs.opensips.org/modules/4-0/userblacklist/#param_use_domain) изменено на true

## usrloc

Дефолтное значение параметра [use_domain](https://docs.opensips.org/modules/4-0/usrloc/#param_use_domain) изменено на true

## uuid

Переменная $uuid может принимать параметр, указывающий версию UUID, которая будет использоваться для генерации.

---

# Ссылки на миграционные заметки и коммиты на GitHub

[Заметки разработчиков по миграции с версии 3.6 на 4.0](https://docs.opensips.org/migration/3-6-0-to-4-0-0/)

[Коммиты на момент релиза](https://github.com/OpenSIPS/opensips/commits/4.0.0)

Таблица переименований MI-функций:
Модуль|Старое название|Новое название
------|---------------|---------------
core|add_blacklist_rule|blacklists:add_rule
core|cache_fetch|cache:fetch
core|cache_remove|cache:remove
core|cache_store|cache:store
core|check_blacklist|blacklists:check
core|check_blacklists|blacklists:check_all
core|del_blacklist_rule|blacklists:del_rule
core|event_subscribe|evi:subscribe
core|events_list|evi:list
core|get_statistics|statistics:get
core|list_blacklists|blacklists:list
core|list_statistics|statistics:list
core|list_tcp_conns|tcp:list
core|mem_pkg_dump|mem:pkg_dump
core|mem_rpm_dump|mem:rpm_dump
core|mem_shm_check|mem:shm_check
core|mem_shm_dump|mem:shm_dump
core|raise_event|evi:raise
core|reset_all_statistics|statistics:reset_all
core|reset_statistics|statistics:reset
core|sr_get_status|status_report:get
core|sr_list_identifiers|status_report:identifiers
core|sr_list_reports|status_report:reports
core|sr_list_status|status_report:status
core|subscribers_list|evi:subscribers
auth_aka|aka_av_add|auth_aka:av_add
auth_aka|aka_av_drop|auth_aka:av_drop
auth_aka|aka_av_drop_all|auth_aka:av_drop_all
auth_aka|aka_av_fail|auth_aka:av_fail
b2b_entities|b2be_list|b2b_entities:list
b2b_entities|ua_session_client_start|b2b_entities:ua_session_client_start
b2b_entities|ua_session_list|b2b_entities:ua_session_list
b2b_entities|ua_session_reply|b2b_entities:ua_session_reply
b2b_entities|ua_session_terminate|b2b_entities:ua_session_terminate
b2b_entities|ua_session_update|b2b_entities:ua_session_update
b2b_logic|b2b_bridge|b2b_logic:bridge
b2b_logic|b2b_list|b2b_logic:list
b2b_logic|b2b_terminate_call|b2b_logic:terminate_call
b2b_logic|b2b_trigger_scenario|b2b_logic:trigger_scenario
b2b_sca|sca_list|b2b_sca:list
benchmark|bm_enable_global|benchmark:enable_global
benchmark|bm_enable_timer|benchmark:enable_timer
benchmark|bm_granularity|benchmark:granularity
benchmark|bm_loglevel|benchmark:loglevel
benchmark|bm_poll_results|benchmark:poll_results
bins|tls_trace|bins:trace
cachedb_local|cache_fetch_chunk|cachedb_local:fetch_chunk
cachedb_local|cache_remove_chunk|cachedb_local:remove_chunk
call_center|cc_agent_login|call_center:agent_login
call_center|cc_dispatch_call_to_agent|call_center:dispatch_call_to_agent
call_center|cc_internal_call_dispatching|call_center:internal_call_dispatching
call_center|cc_list_agents|call_center:list_agents
call_center|cc_list_calls|call_center:list_calls
call_center|cc_list_flows|call_center:list_flows
call_center|cc_list_queue|call_center:list_queue
call_center|cc_reload|call_center:reload
call_center|cc_reset_stats|call_center:reset_stats
callops|call_hold|callops:hold
callops|call_transfer|callops:transfer
callops|call_unhold|callops:unhold
carrierroute|cr_activate_host|carrierroute:activate_host
carrierroute|cr_add_host|carrierroute:add_host
carrierroute|cr_deactivate_host|carrierroute:deactivate_host
carrierroute|cr_delete_host|carrierroute:delete_host
carrierroute|cr_dump_routes|carrierroute:dump_routes
carrierroute|cr_reload_routes|carrierroute:reload_routes
carrierroute|cr_replace_host|carrierroute:replace_host
clusterer|cluster_broadcast_mi|clusterer:broadcast_mi
clusterer|cluster_send_mi|clusterer:send_mi
clusterer|clusterer_list|clusterer:list
clusterer|clusterer_list_cap|clusterer:list_cap
clusterer|clusterer_list_shtags|clusterer:list_shtags
clusterer|clusterer_list_topology|clusterer:list_topology
clusterer|clusterer_reload|clusterer:reload
clusterer|clusterer_remove_node|clusterer:remove_node
clusterer|clusterer_set_cap_status|clusterer:set_cap_status
clusterer|clusterer_set_status|clusterer:set_status
clusterer|clusterer_shtag_set_active|clusterer:shtag_set_active
config|config_flush|config:flush
config|config_list|config:list
config|config_push|config:push
config|config_push_bulk|config:push_bulk
config|config_reload|config:reload
cfgutils|check_config_hash|cfgutils:check_config_hash
cfgutils|get_config_hash|cfgutils:get_config_hash
cfgutils|rand_get_prob|cfgutils:rand_get_prob
cfgutils|rand_reset_prob|cfgutils:rand_reset_prob
cfgutils|rand_set_prob|cfgutils:rand_set_prob
cfgutils|shv_get|cfgutils:shv_get
cfgutils|shv_set|cfgutils:shv_set
cpl_c|GET_CPL|cpl_c:get
cpl_c|LOAD_CPL|cpl_c:load
cpl_c|REMOVE_CPL|cpl_c:remove
db_berkeley|bdb_reload|db_berkeley:reload
db_flatstore|flat_rotate|db_flatstore:rotate
db_text|dbt_dump|db_text:dump
db_text|dbt_reload|db_text:reload
db_virtual|db_get|db_virtual:get
db_virtual|db_set|db_virtual:set
dialog|dlg_cluster_sync|dialog:cluster_sync
dialog|dlg_db_sync|dialog:db_sync
dialog|dlg_end_dlg|dialog:end_dlg
dialog|dlg_list|dialog:list
dialog|dlg_list_ctx|dialog:list_ctx
dialog|dlg_push_var|dialog:push_var
dialog|dlg_restore_db|dialog:restore_db
dialog|dlg_send_sequential|dialog:send_sequential
dialog|dlg_set_profile|dialog:set_profile
dialog|dlg_unset_profile|dialog:unset_profile
dialog|set_dlg_profile|dialog:set_profile
dialog|unset_dlg_profile|dialog:unset_profile
dialog|list_all_profiles|dialog:list_all_profiles
dialog|profile_end_dlgs|dialog:profile_end_dlgs
dialog|profile_get_size|dialog:profile_get_size
dialog|profile_get_values|dialog:profile_get_values
dialog|profile_list_dlgs|dialog:profile_list_dlgs
dialplan|dp_reload|dialplan:reload
dialplan|dp_show_partition|dialplan:show_partition
dialplan|dp_translate|dialplan:translate
dispatcher|ds_list|dispatcher:list
dispatcher|ds_push_script_attrs|dispatcher:push_script_attrs
dispatcher|ds_reload|dispatcher:reload
dispatcher|ds_set_state|dispatcher:set_state
domain|domain_dump|domain:dump
domain|domain_reload|domain:reload
drouting|dr_carrier_status|drouting:carrier_status
drouting|dr_enable_probing|drouting:enable_probing
drouting|dr_gw_status|drouting:gw_status
drouting|dr_number_routing|drouting:number_routing
drouting|dr_reload|drouting:reload
drouting|dr_reload_status|drouting:reload_status
event_flatstore|evi_flat_rotate|event_flatstore:rotate
fraud_detection|fraud_reload|fraud_detection:reload
fraud_detection|show_fraud_stats|fraud_detection:show_stats
freeswitch_scripting|fs_list|freeswitch_scripting:list
freeswitch_scripting|fs_reload|freeswitch_scripting:reload
freeswitch_scripting|fs_subscribe|freeswitch_scripting:subscribe
freeswitch_scripting|fs_unsubscribe|freeswitch_scripting:unsubscribe
gflags|get_gflags|gflags:get
gflags|is_gflag|gflags:check
gflags|reset_gflag|gflags:reset
gflags|set_gflag|gflags:set
httpd|httpd_list_root_path|httpd:list_root_path
imc|imc_list_members|imc:list_members
imc|imc_list_rooms|imc:list_rooms
load_balancer|lb_list|load_balancer:list
load_balancer|lb_reload|load_balancer:reload
load_balancer|lb_resize|load_balancer:resize
load_balancer|lb_status|load_balancer:status
lua|watch|lua:watch
media_exchange|media_exchange_from_call_to_uri|media_exchange:from_call_to_uri
media_exchange|media_exchange_from_call_to_uri_body|media_exchange:from_call_to_uri_body
media_exchange|media_fork_from_call_to_uri|media_exchange:fork_from_call_to_uri
media_exchange|media_terminate|media_exchange:terminate
mqueue|mq_fetch|mqueue:fetch
mqueue|mq_get_size|mqueue:get_size
mqueue|mq_get_sizes|mqueue:get_sizes
msrp|msrp_trace|msrp:trace
msrp_gateway|msrp_gw_end_session|msrp_gateway:end_session
msrp_gateway|msrp_gw_list_sessions|msrp_gateway:list_sessions
msrp_ua|msrp_ua_end_session|msrp_ua:end_session
msrp_ua|msrp_ua_list_sessions|msrp_ua:list_sessions
msrp_ua|msrp_ua_send_message|msrp_ua:send_message
msrp_ua|msrp_ua_start_session|msrp_ua:start_session
nathelper|nh_enable_ping|nathelper:enable_ping
opentelemetry|otel_enable|opentelemetry:enable
permissions|address_dump|permissions:address_dump
permissions|address_reload|permissions:address_reload
permissions|allow_uri|permissions:allow_uri
permissions|subnet_dump|permissions:subnet_dump
pi_http|pi_reload_tbls_and_cmds|pi_http:reload_tbls_and_cmds
pike|pike_list|pike:list
pike|pike_rm|pike:rm
presence|pres_expose|presence:expose
presence|pres_phtable_list|presence:phtable_list
presence|refreshWatchers|presence:refresh_watchers
presence|cleanup|presence:cleanup
presence|subs_phtable_list|presence:subs_phtable_list
presence_dfks|dfks_set_feature|presence_dfks:set_feature
pua_mi|pua_publish|pua_mi:publish
pua_mi|pua_subscribe|pua_mi:subscribe
qrouting|qr_disable_dst|qrouting:disable_dst
qrouting|qr_enable_dst|qrouting:enable_dst
qrouting|qr_reload|qrouting:reload
qrouting|qr_status|qrouting:status
rate_cacher|rc_addClient|rate_cacher:addClient
rate_cacher|rc_addVendor|rate_cacher:addVendor
rate_cacher|rc_deleteClient|rate_cacher:deleteClient
rate_cacher|rc_deleteClientRate|rate_cacher:deleteClientRate
rate_cacher|rc_deleteVendor|rate_cacher:deleteVendor
rate_cacher|rc_deleteVendorRate|rate_cacher:deleteVendorRate
rate_cacher|rc_getClientPrice|rate_cacher:getClientPrice
rate_cacher|rc_getVendorPrice|rate_cacher:getVendorPrice
rate_cacher|rc_reloadClientRate|rate_cacher:reloadClientRate
rate_cacher|rc_reloadVendorRate|rate_cacher:reloadVendorRate
ratelimit|rl_dump_pipe|ratelimit:dump_pipe
ratelimit|rl_get_pid|ratelimit:get_pid
ratelimit|rl_list|ratelimit:list
ratelimit|rl_reset_pipe|ratelimit:reset_pipe
ratelimit|rl_set_pid|ratelimit:set_pid
regex|regex_match|regex:match
regex|regex_match_group|regex:match_group
regex|regex_reload|regex:reload
rls|rls_update_subscriptions|rls:update_subscriptions
rtp_relay|rtp_relay_list|rtp_relay:list
rtp_relay|rtp_relay_update|rtp_relay:update
rtp_relay|rtp_relay_update_callid|rtp_relay:update_callid
rtpengine|rtpengine_enable|rtpengine:enable
rtpengine|rtpengine_reload|rtpengine:reload
rtpengine|rtpengine_show|rtpengine:show
rtpengine|teardown|rtpengine:teardown
rtpproxy|rtpproxy_enable|rtpproxy:enable
rtpproxy|rtpproxy_reload|rtpproxy:reload
rtpproxy|rtpproxy_show|rtpproxy:show
sipcapture|sip_capture|sipcapture:capture
sockets_mgm|sockets_list|sockets_mgm:list
sockets_mgm|sockets_reload|sockets_mgm:reload
sql_cacher|sql_cacher_reload|sql_cacher:reload
stir_shaken|stir_shaken_ca_reload|stir_shaken:ca_reload
stir_shaken|stir_shaken_crl_reload|stir_shaken:crl_reload
tcp|tcp_trace|tcp:trace
tcp_mgm|tcp_reload|tcp_mgm:reload
tls|tls_trace|tls:trace
tls_mgm|tls_list|tls_mgm:list
tls_mgm|tls_reload|tls_mgm:reload
tm|t_hash|tm:hash
tm|t_reply|tm:reply
tm|t_uac_cancel|tm:uac_cancel
tm|t_uac_dlg|tm:uac_dlg
tracer|trace_start|tracer:start
tracer|trace_stop|tracer:stop
tracer|trace|tracer:trace
trie|trie_number_delete|trie:number_delete
trie|trie_number_upsert|trie:number_upsert
trie|trie_reload|trie:reload
trie|trie_reload_status|trie:reload_status
trie|trie_search|trie:search
uac_registrant|reg_delete|uac_registrant:delete
uac_registrant|reg_disable|uac_registrant:disable
uac_registrant|reg_enable|uac_registrant:enable
uac_registrant|reg_force_register|uac_registrant:force_register
uac_registrant|reg_list|uac_registrant:list
uac_registrant|reg_reload|uac_registrant:reload
uac_registrant|reg_upsert|uac_registrant:upsert
userblacklist|reload_blacklist|userblacklist:reload
usrloc|ul_add|usrloc:add
usrloc|ul_cluster_sync|usrloc:cluster_sync
usrloc|ul_dump|usrloc:dump
usrloc|ul_flush|usrloc:flush
usrloc|ul_rm|usrloc:rm
usrloc|ul_rm_contact|usrloc:rm_contact
usrloc|ul_show_contact|usrloc:show_contact
usrloc|ul_sync|usrloc:sync
ws|ws_trace|ws:trace
wss|wss_trace|wss:trace
xcap_client|refreshXcapDoc|xcap_client:refreshXcapDoc


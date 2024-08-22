# OpenSIPS 3.5 информация по релизу

[Обзор разработчиков по изменениям](https://www.opensips.org/About/Version-Overview-3-5-0)

[Список нововведений в релизе](https://www.opensips.org/About/Version-3-5-0)

---

# Реализация IMS в OpenSIPS

[Заметки рабочей группы на этапе разработки](https://github.com/OpenSIPS/opensips/wiki/IMS-OpenSIPS-Working-Group)

[Diameter в режиме сервера для IMS потоков](https://blog.opensips.org/2024/03/07/diameter-server-support-for-ims-flows-in-opensips-3-5/)

[Построение S-CSCF (Serving – Call Session Control Function) компонента](https://blog.opensips.org/2024/03/21/build-an-ims-using-opensips-3-5-s-cscf-part-1/)

[Поддержка HTTP/2 сервера](https://blog.opensips.org/2024/03/27/http-2-server-support-for-next-generation-services-in-opensips-3-5/)

[Публикация IEEE Computer Society на тему серверов приложений IMS](https://www.hit.bme.hu/~jakab/edu/litr/SDP_IMS/IMS_AppSrv_04510880.pdf)

[Статья о протоколах VoLTE интерфейсов в IMS стеке](https://www.telecomtutorial.info/post/volte-interfaces-protocols-ims-stack)

[Описание потоков VoNR звонков](https://telcomaglobal.com/p/vonr-call-flow)

[Описание falllback-а 5G (VoNR) звонков на режим 4G](https://blog.3g4g.co.uk/2020/02/eps-fallback-expected-in-5g-standalone.html)

[Видео со ссылкой на тайм-код](https://www.youtube.com/watch?v=g_cfiZXBiCo&t=0s) и [презентация](https://docs.google.com/presentation/d/1XHxT_mP5tgdsM2yXMjqtxwRdqibj4m5DTQe5o33EgsE) доклада по обновлениям OpenSIPS

[Видео со ссылкой на тайм-код](https://www.youtube.com/watch?v=g_cfiZXBiCo&t=8780s) и [презентация](https://www.opensips.org/events/Summit-2024Valencia/assets/presentations/OpenSIPS_Summit_2024_Giovanni_Maruzzeli_5G_and_IMS_what_why_how.pdf) доклада с описанием структуры работы IMS и экспериментов с применением IMS компонентов OpenSIPS и Kamailio

[Видео со ссылкой на тайм-код](https://www.youtube.com/watch?v=g_cfiZXBiCo&t=10680s) и [презентация](https://docs.google.com/presentation/d/1USfqYfz0kxbLs1VOEzh9cRT95jKlA2HMYi-WMo3Hg3s) доклада по деталям реализации CSCF компонентов IMS с применением модулей OpenSIPS

---

# Документация по новым модулям

## auth_aka

[Документация модуля](https://opensips.org/docs/modules/3.5.x/auth_aka.html)

## aka_av_diameter

[Документация модуля](https://opensips.org/docs/modules/3.5.x/aka_av_diameter.html)

## http2d

[Документация модуля](https://opensips.org/docs/modules/3.5.x/http2d.html)

## proto_ipsec

[Документация модуля](https://opensips.org/docs/modules/3.5.x/proto_ipsec.html)

## launch_darkly

[Документация модуля](https://opensips.org/docs/modules/3.5.x/launch_darkly.html)

[Статья в блоге](https://blog.opensips.org/2024/03/04/launchdarkly-integration-with-opensips-3-5/)

## mqueue

[Документация модуля](https://opensips.org/html/docs/modules/3.5.x/mqueue.html)

## presence_reginfo

[Документация модуля](https://opensips.org/docs/modules/3.5.x/presence_reginfo.html)

## pua_reginfo

[Документация модуля](https://opensips.org/docs/modules/3.5.x/pua_reginfo.html)

## sqlops (замена avpops)

[Документация модуля](https://opensips.org/docs/modules/3.5.x/sqlops.html)

[Статья в блоге](https://blog.opensips.org/2024/03/13/the-sql-support-reloaded/)

---

# Обновления по ранее существовавшим модулям

## aaa_diameter

Новая функция [dm_send_request()](https://opensips.org/docs/modules/3.5.x/aaa_diameter.html#afunc_dm_send_request)

[Реализация Diameter-сервера](https://opensips.org/docs/modules/3.5.x/aaa_diameter.html#diameter_server)

## avpops

Поддержка прекращена. Вместо него создан модуль [sqlops](https://opensips.org/docs/modules/3.5.x/sqlops.html)

## b2b_entities

Переделана обработка транзакций для соответствия RFC 3261 (секция 14.2)

## b2b_logic

Добавлен флаг late_bye в функцию [b2b_bridge_request()](https://opensips.org/docs/modules/3.5.x/b2b_logic.html#func_b2b_bridge_request) и его обработка параметром модуля [old_entity_term_delay](https://opensips.org/docs/modules/3.5.x/b2b_logic.html#param_old_entity_term_delay)

## cachedb_local

Новая MI функция [cache_fetch_chunk()](https://opensips.org/html/docs/modules/3.5.x/cachedb_local.html#mi_cache_fetch_chunk)

## clusterer

Новый параметр модуля [enable_rerouting](https://opensips.org/docs/modules/3.5.x/clusterer.html#param_enable_rerouting)

## db_text

Новый параметр модуля [buffer_size](https://opensips.org/docs/modules/3.5.x/db_text#param_buffer_size)

## dialog

Функцию [get_profile_size()](https://opensips.org/html/docs/modules/3.5.x/dialog.html#func_get_profile_size) теперь можно использовать в любых видах route-ов

## dispatcher

Параметры ping_from, ping_method и persistent_state теперь можно настраивать отдельно для каждой [партиции](https://opensips.org/docs/modules/3.5.x/dispatcher.html#param_partition)

## drouting

Новый параметр модуля [generate_data_checksum](https://opensips.org/html/docs/modules/3.5.x/drouting.html#param_generate_data_checksum)

## event_rabbitmq

Новый параметр модуля [timeout](https://opensips.org/html/docs/modules/3.5.x/event_rabbitmq.html#param_timeout)

## freeswitch

Улучшения взаимодействия с ESL сокетом сервиса

## httpd

Новый параметр модуля [conn_timeout](https://opensips.org/html/docs/modules/3.5.x/httpd.html#param_conn_timeout)

## presence

Новый параметр модуля [cluster_be_active_shtag](https://opensips.org/html/docs/modules/3.5.x/presence.html#param_cluster_be_active_shtag)

## prometheus

Функцию [get_profile_size()](https://opensips.org/html/docs/modules/3.5.x/dialog.html#func_get_profile_size) теперь можно использовать в любых видах route-ов

## proto_hep

Добавлена поддержка TLS в качестве транспортного протокола к HEP-серверу

## rabbitmq

Новые параметры модуля [timeout](https://opensips.org/html/docs/modules/3.5.x/rabbitmq.html#param_timeout) и [connect_timeout](https://opensips.org/html/docs/modules/3.5.x/rabbitmq.html#param_connect_timeout)

## regex

Новые MI функции [regex_match](https://opensips.org/html/docs/modules/3.5.x/regex.html#mi_regex_match) и [regex_match_group](https://opensips.org/html/docs/modules/3.5.x/regex.html#mi_regex_match_group)

## registrar

Функция [remove()](https://opensips.org/html/docs/modules/3.5.x/registrar.html#func_remove) теперь может принимать в качестве параметра bflag, чтобы отфильтровать удаляемые записи

## sipmsgops

Новая функция [append_body_to_reply()](https://opensips.org/html/docs/modules/3.5.x/sipmsgops.html#func_append_body_to_reply)

Новая функция [sip_to_json()](https://opensips.org/html/docs/modules/3.5.x/sipmsgops.html#func_sip_to_json)

## siprec

Новая переменная [$siprec](https://opensips.org/html/docs/modules/3.5.x/siprec#pv_siprec)

## stir_shaken

Новая функция [stir_shaken_disengagement()](https://opensips.org/docs/modules/3.5.x/stir_shaken.html#stir_shaken_disengagement)

Новый параметр модуля [e164_max_length](https://opensips.org/docs/modules/3.5.x/stir_shaken.html#param_e164_max_length)

## sql_cacher

Тип DOUBLE теперь отдается как строка

Новый параметр модуля [bigint_to_str](https://opensips.org/html/docs/modules/3.5.x/sql_cacher.html#param_bigint_to_str)

## tm

Новая переменная [$T_branch_last_reply_code](https://opensips.org/html/docs/modules/3.5.x/tm.html#pv_T_branch_last_reply_code)

Новые параметры модуля [local_request_route](https://opensips.org/html/docs/modules/3.5.x/tm.html#param_local_request_route) и [local_reply_route](https://opensips.org/html/docs/modules/3.5.x/tm.html#param_local_reply_route)

## uac

Новая функция [uac_inc_cseq()](https://opensips.org/html/docs/modules/3.5.x/uac.html#func_uac_inc_cseq)

## uac_registrant

Новый параметр модуля [failure_retry_interval](https://opensips.org/html/docs/modules/3.5.x/uac_registrant.html#param_failure_retry_interval)

Новая MI функция [reg_force_register()](https://opensips.org/html/docs/modules/3.5.x/uac_registrant.html#mi_reg_force_register)

## usrloc

Новые функции [ul_add_key()](https://opensips.org/docs/modules/3.5.x/usrloc.html#func_ul_add_key), [ul_get_key()](https://opensips.org/docs/modules/3.5.x/usrloc.html#func_ul_get_key) и [ul_del_key()](https://opensips.org/docs/modules/3.5.x/usrloc.html#func_ul_del_key)

---

# Ссылки на миграционные заметки, ChangeLog и коммиты на GitHub

[Заметки разработчиков по миграции с версии 3.4 на 3.5](https://www.opensips.org/Documentation/Migration-3-4-0-to-3-5-0)

[ChangeLog 3.5.0 - 3.5.1](https://opensips.org/pub/opensips/3.5.1/ChangeLog)

[Коммиты на момент релиза](https://github.com/OpenSIPS/opensips/commits/3.5.0)


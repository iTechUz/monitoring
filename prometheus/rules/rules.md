# Alertmanager: qaysi alert kimga, qachon va qanchalik tez-tez yuborilishini hal qiladi.
# Prometheus faqat "bu alert yonmoqda" deb xabar beradi. Yetkazib berish bilan bog‘liq hamma narsa shu yerda sozlanadi.
#
# ${VAR} o‘rinbosarlari (placeholders) Alertmanager ishga tushishidan oldin .env faylidan entrypoint.sh tomonidan to‘ldiriladi.

# Xabar shablonlari. entrypoint.sh ularni /tmp/am/templates ichiga render qiladi.
templates:  # yuklanadigan xabar shablon fayllari
  - /tmp/am/templates/*.tmpl  # render qilingan nusxalar (entrypoint.sh ${VAR} larni to‘ldiradi)

# Routing daraxti. Har bir alert yuqoridan kiradi va birinchi mos keladigan bola route’ga tushadi.
# Yuqori route’dagi sozlamalar standart hisoblanadi; bola route’lar ularni meros oladi, agar bekor qilmasa.
route:  # routing daraxtining ildizi
  receiver: telegram-critical       # hech bir bola route mos kelmagan alertlar uchun zaxira (masalan, severity yorlig‘i yo‘q bo‘lsa)

  # Shu yorliqlar bo‘yicha bir xil qiymatga ega alertlar bitta xabarga birlashtiriladi.
  # alertname + instance + name = har bir muammo uchun har bir host/container bo‘yicha bitta xabar,
  # hamma alertlar uchun alohida xabar yoki hammasi uchun bitta ulkan xabar o‘rniga.
  # "container" vmalert’dan keladigan log alertlari uchun ham xuddi shunday ishlaydi, ular service/container tashiydi.
  group_by: [alertname, instance, name, container]  # bitta xabar guruhini belgilovchi yorliqlar

  # Yangi guruhning birinchi alertidan keyin yuborishdan oldin 30s kutish.
  # Sababi: muammolar kamdan-kam yolg‘iz keladi. Agar host tushsa, bir necha soniya ichida bir nechta alert yonadi.
  # Kutish ularni alohida-alohida portlashlar o‘rniga bitta xabarga yig‘ish imkonini beradi.
  # Pastroq = birinchi bildirishnoma tezroq, shovqin ko‘proq. Yuqoriroq = xotirjamroq, lekin eshitish sekinroq.
  group_wait: 30s  # yangi guruhning birinchi xabari shuncha kutadi

  # Guruh yuborilgandan so‘ng, shu guruhdagi YANGI alertlar haqida yangilanish yuborishdan oldin 5m kutish.
  # Sababi: tebranuvchi yoki o‘sayotgan hodisa har bir necha soniyada xabar chiqarishini to‘xtatadi.
  # group_interval: 5m  # bir guruh yangilanishlari orasidagi minimal interval

  # Agar alert hali ham yonayotgan bo‘lsa va hech narsa o‘zgarmagan bo‘lsa, 4 soatdan keyin qayta yuborish.
  # Sababi: muammo hal qilinmaganini eslatish, lekin spam qilmasdan. Quyida severity bo‘yicha bekor qilinadi.
  repeat_interval: 4h  # o‘zgarmagan, hali yonayotgan alertlarni shundan keyin qayta yuborish

  routes:  # bola route’lar, yuqoridan pastga tekshiriladi; birinchi mos kelgani g‘olib
    # Watchdog ataylab doim yonib turadi. U Telegram’ga yetib bormasligi kerak.
    # Grafana uning VictoriaMetrics’da mavjudligini tekshiradi; agar yo‘qolsa, pipeline buzilgan.
    - matchers: [alertname="Watchdog"]  # faqat Watchdog alerti
      receiver: blackhole  # uni tashlab yuborish (Grafana Watchdog’ni kuzatadi)

    # Demo containerlar va exporterlar (prometheus/exporters/*.yml va sites.yml da env="demo") ataylab
    # tushgan yoki shovqinli. Ularning alertlari Grafana’da ko‘rinadi, lekin Telegram’ga yuborilmaydi.
    - matchers: [env="demo"]  # demo targetlardan kelgan alertlar
      receiver: blackhole  # ularni tashlab yuborish

    # Deploy bildirishnomasi (ContainerUpdated, category=deploys): bitta jim xabar, eslatma yo‘q, "resolved" davomi yo‘q.
    - matchers: [category="deploys"]  # container yangi image bilan ishga tushdi
      receiver: deploys  # Deploys mavzusi, jim, faqat firing holati
      repeat_interval: 24h  # baribir 10 daqiqadan keyin hal bo‘ladi

    # Har bir kategoriya uchun bitta Telegram mavzusi (har bir qoidada category yorlig‘i, .env da TELEGRAM_TOPIC_<CATEGORY>).
    # Mavzu ichida priority ovoz va eslatmalarni hal qiladi (shablon P1/P2 da TELEGRAM_MENTIONS ni teglaydi):
    #   P1  foydalanuvchilar hozir zarar ko‘rmoqda        baland    har 30m eslat
    #   P2  pasaygan / buzilish arafasida                 baland    har 1h eslat
    #   P3  ish vaqtida                                   jim       har 24h eslat
    # Mavzu id si yo‘q kategoriya critical / warning chatga qaytadi (entrypoint.sh ga qarang).
    - matchers: [category="server"]  # server kategoriyasidagi alertlar
      routes:  # priority bo‘yicha ajratish
        - { matchers: [priority="P1"], receiver: server-critical, repeat_interval: 30m }
        - { matchers: [priority="P2"], receiver: server-critical, repeat_interval: 1h, mute_time_intervals: [maintenance] }
        - { matchers: [priority="P3"], receiver: server-warning, repeat_interval: 24h, mute_time_intervals: [maintenance] }
    - matchers: [category="containers"]  # containers kategoriyasidagi alertlar
      routes:  # priority bo‘yicha ajratish
        - { matchers: [priority="P1"], receiver: containers-critical, repeat_interval: 30m }
        - { matchers: [priority="P2"], receiver: containers-critical, repeat_interval: 1h, mute_time_intervals: [maintenance] }
        - { matchers: [priority="P3"], receiver: containers-warning, repeat_interval: 24h, mute_time_intervals: [maintenance] }
    - matchers: [category="sites"]  # sites kategoriyasidagi alertlar
      routes:  # priority bo‘yicha ajratish
        - { matchers: [priority="P1"], receiver: sites-critical, repeat_interval: 30m }
        - { matchers: [priority="P2"], receiver: sites-critical, repeat_interval: 1h, mute_time_intervals: [maintenance] }
        - { matchers: [priority="P3"], receiver: sites-warning, repeat_interval: 24h, mute_time_intervals: [maintenance] }
    - matchers: [category="database"]  # database kategoriyasidagi alertlar
      routes:  # priority bo‘yicha ajratish
        - { matchers: [priority="P1"], receiver: database-critical, repeat_interval: 30m }
        - { matchers: [priority="P2"], receiver: database-critical, repeat_interval: 1h, mute_time_intervals: [maintenance] }
        - { matchers: [priority="P3"], receiver: database-warning, repeat_interval: 24h, mute_time_intervals: [maintenance] }
    - matchers: [category="logs"]  # logs kategoriyasidagi alertlar
      routes:  # priority bo‘yicha ajratish
        - { matchers: [priority="P1"], receiver: logs-critical, repeat_interval: 30m }
        - { matchers: [priority="P2"], receiver: logs-critical, repeat_interval: 1h, mute_time_intervals: [maintenance] }
        - { matchers: [priority="P3"], receiver: logs-warning, repeat_interval: 24h, mute_time_intervals: [maintenance] }
    - matchers: [category="sre"]  # sre kategoriyasidagi alertlar
      routes:  # priority bo‘yicha ajratish
        - { matchers: [priority="P1"], receiver: sre-critical, repeat_interval: 30m }
        - { matchers: [priority="P2"], receiver: sre-critical, repeat_interval: 1h, mute_time_intervals: [maintenance] }
        - { matchers: [priority="P3"], receiver: sre-warning, repeat_interval: 24h, mute_time_intervals: [maintenance] }

    # category yorlig‘i yo‘q alertlar (custom qoidalar, make test-alert): umumiy critical / warning chat.
    - matchers: [severity="critical"]  # severity=critical yorlig‘i bilan belgilangan alertlar
      receiver: telegram-critical  # telegram-critical receiver orqali yuborish
      repeat_interval: 1h  # critical: har soatda eslat
      mute_time_intervals: [maintenance]  # bu oynalarda bildirishnomalarni ushlab tur

    # Warning: jim Telegram xabari (ovozsiz), har 4 soatda eslatma.
    - matchers: [severity="warning"]  # severity=warning yorlig‘i bilan belgilangan alertlar
      receiver: telegram-warning  # telegram-warning receiver orqali yuborish
      repeat_interval: 4h  # o‘zgarmagan, hali yonayotgan alertlarni shundan keyin qayta yuborish
      mute_time_intervals: [maintenance]  # bu oynalarda bildirishnomalarni ushlab tur

# Nomlangan vaqt oynalari. Route’lar ularni mute_time_intervals da ishlatadi.
# Jim turgan vaqtda alertlar ushlab turiladi, tashlab yuborilmaydi: agar oyna tugagach hali ham yonayotgan bo‘lsa, yuboriladi.
# Bir martalik ishlar uchun silence dan foydalaning (UI :9093 yoki xabardagi "Silence" havolasi).
time_intervals:  # nomlangan vaqt oynalari / oyna ta’riflari
  - name: maintenance  # oyna nomi, mute_time_intervals da ishlatiladi
    time_intervals:  # nomlangan vaqt oynalari / oyna ta’riflari
      - times:  # kun ichidagi vaqt oraliqlari
          - start_time: "02:00"     # kunlik rejalashtirilgan ish oynasi, masalan, tungi deploy yoki backup
            end_time: "03:00"  # oyna tugashi (kirmaydi)
        location: Asia/Tashkent     # bu bo‘lmasa, vaqtlar UTC bo‘yicha
        # Ixtiyoriy filtrlar: weekdays: ['saturday'], days_of_month: ['1'], months: ['january']

# Xabarlar qayerga ketadi. Har bir receiver bir nechta integratsiyaga ega bo‘lishi mumkin (Telegram, email, webhook...).
receivers:  # bildirishnoma manzillari
  - name: telegram-critical  # critical alertlar uchun receiver
    telegram_configs:  # bu receiver’ning Telegram integratsiyasi(lari)
      - bot_token: ${TELEGRAM_BOT_TOKEN}      # @BotFather dan
        chat_id: ${TELEGRAM_CHAT_ID}          # foydalanuvchi, guruh (-100...) yoki kanal id
        message_thread_id: ${TELEGRAM_TOPIC_ID}  # guruhdagi forum mavzusi; bo‘sh = umumiy chat
        parse_mode: HTML                      # shablon <b> va <a href> teglaridan foydalanadi
        send_resolved: true                   # muammo hal bo‘lganda ✅ ham yuboriladi
        disable_notifications: false          # ovoz / bildirishnoma chiqarish
        message: '{{ template "telegram.message" . }}'   # templates/telegram.tmpl da belgilangan

  - name: telegram-warning  # warning alertlar uchun receiver
    telegram_configs:  # bu receiver’ning Telegram integratsiyasi(lari)
      - bot_token: ${TELEGRAM_BOT_TOKEN}  # .env dan bot token
        chat_id: ${TELEGRAM_WARNING_CHAT_ID}  # agar o‘rnatilmasa, TELEGRAM_CHAT_ID ga tushadi
        message_thread_id: ${TELEGRAM_WARNING_TOPIC_ID}  # warning uchun forum mavzusi; bo‘sh = umumiy chat
        parse_mode: HTML  # <b> va <a> teglariga ruxsat
        send_resolved: true  # hal bo‘lganda ✅ ham yuboriladi
        disable_notifications: true           # jim yetkaziladi: ko‘rinadi, lekin ovozsiz
        message: '{{ template "telegram.message" . }}'  # matn templates/telegram.tmpl dan yig‘iladi

  # Kategoriya bo‘yicha receiverlar. ${TG_<CATEGORY>_<CRIT|WARN>_CHAT/_TOPIC} entrypoint.sh tomonidan o‘rnatiladi:
  # agar TELEGRAM_TOPIC_<CATEGORY> o‘rnatilgan bo‘lsa kategoriya mavzusi, aks holda yuqoridagi umumiy chat/mavzu.
  - name: server-critical  # server mavzusi, critical: baland
    telegram_configs:  # bu receiver’ning Telegram integratsiyasi(lari)
      - bot_token: ${TELEGRAM_BOT_TOKEN}  # .env dan bot token
        chat_id: ${TG_SERVER_CRIT_CHAT}  # mavzu guruhi
        message_thread_id: ${TG_SERVER_CRIT_TOPIC}  # forum mavzusi; bo‘sh = umumiy chat
        parse_mode: HTML  # <b>, <i> va <a> teglariga ruxsat
        send_resolved: true  # hal bo‘lganda ✅ ham yuboriladi
        disable_notifications: false  # ovoz chiqarish
        message: '{{ template "telegram.message" . }}'  # matn templates/telegram.tmpl dan yig‘iladi

  - name: server-warning  # server mavzusi, warning: jim
    telegram_configs:  # bu receiver’ning Telegram integratsiyasi(lari)
      - bot_token: ${TELEGRAM_BOT_TOKEN}  # .env dan bot token
        chat_id: ${TG_SERVER_WARN_CHAT}  # mavzu guruhi
        message_thread_id: ${TG_SERVER_WARN_TOPIC}  # forum mavzusi; bo‘sh = umumiy chat
        parse_mode: HTML  # <b>, <i> va <a> teglariga ruxsat
        send_resolved: true  # hal bo‘lganda ✅ ham yuboriladi
        disable_notifications: true  # jim yetkaziladi
        message: '{{ template "telegram.message" . }}'  # matn templates/telegram.tmpl dan yig‘iladi

  - name: containers-critical  # containers mavzusi, critical: baland
    telegram_configs:  # bu receiver’ning Telegram integratsiyasi(lari)
      - bot_token: ${TELEGRAM_BOT_TOKEN}  # .env dan bot token
        chat_id: ${TG_CONTAINERS_CRIT_CHAT}  # mavzu guruhi
        message_thread_id: ${TG_CONTAINERS_CRIT_TOPIC}  # forum mavzusi; bo‘sh = umumiy chat
        parse_mode: HTML  # <b>, <i> va <a> teglariga ruxsat
        send_resolved: true  # hal bo‘lganda ✅ ham yuboriladi
        disable_notifications: false  # ovoz chiqarish
        message: '{{ template "telegram.message" . }}'  # matn templates/telegram.tmpl dan yig‘iladi

  - name: containers-warning  # containers mavzusi, warning: jim
    telegram_configs:  # bu receiver’ning Telegram integratsiyasi(lari)
      - bot_token: ${TELEGRAM_BOT_TOKEN}  # .env dan bot token
        chat_id: ${TG_CONTAINERS_WARN_CHAT}  # mavzu guruhi
        message_thread_id: ${TG_CONTAINERS_WARN_TOPIC}  # forum mavzusi; bo‘sh = umumiy chat
        parse_mode: HTML  # <b>, <i> va <a> teglariga ruxsat
        send_resolved: true  # hal bo‘lganda ✅ ham yuboriladi
        disable_notifications: true  # jim yetkaziladi
        message: '{{ template "telegram.message" . }}'  # matn templates/telegram.tmpl dan yig‘iladi

  - name: sites-critical  # sites mavzusi, critical: baland
    telegram_configs:  # bu receiver’ning Telegram integratsiyasi(lari)
      - bot_token: ${TELEGRAM_BOT_TOKEN}  # .env dan bot token
        chat_id: ${TG_SITES_CRIT_CHAT}  # mavzu guruhi
        message_thread_id: ${TG_SITES_CRIT_TOPIC}  # forum mavzusi; bo‘sh = umumiy chat
        parse_mode: HTML  # <b>, <i> va <a> teglariga ruxsat
        send_resolved: true  # hal bo‘lganda ✅ ham yuboriladi
        disable_notifications: false  # ovoz chiqarish
        message: '{{ template "telegram.message" . }}'  # matn templates/telegram.tmpl dan yig‘iladi

  - name: sites-warning  # sites mavzusi, warning: jim
    telegram_configs:  # bu receiver’ning Telegram integratsiyasi(lari)
      - bot_token: ${TELEGRAM_BOT_TOKEN}  # .env dan bot token
        chat_id: ${TG_SITES_WARN_CHAT}  # mavzu guruhi
        message_thread_id: ${TG_SITES_WARN_TOPIC}  # forum mavzusi; bo‘sh = umumiy chat
        parse_mode: HTML  # <b>, <i> va <a> teglariga ruxsat
        send_resolved: true  # hal bo‘lganda ✅ ham yuboriladi
        disable_notifications: true  # jim yetkaziladi
        message: '{{ template "telegram.message" . }}'  # matn templates/telegram.tmpl dan yig‘iladi

  - name: database-critical  # database mavzusi, critical: baland
    telegram_configs:  # bu receiver’ning Telegram integratsiyasi(lari)
      - bot_token: ${TELEGRAM_BOT_TOKEN}  # .env dan bot token
        chat_id: ${TG_DATABASE_CRIT_CHAT}  # mavzu guruhi
        message_thread_id: ${TG_DATABASE_CRIT_TOPIC}  # forum mavzusi; bo‘sh = umumiy chat
        parse_mode: HTML  # <b>, <i> va <a> teglariga ruxsat
        send_resolved: true  # hal bo‘lganda ✅ ham yuboriladi
        disable_notifications: false  # ovoz chiqarish
        message: '{{ template "telegram.message" . }}'  # matn templates/telegram.tmpl dan yig‘iladi

  - name: database-warning  # database mavzusi, warning: jim
    telegram_configs:  # bu receiver’ning Telegram integratsiyasi(lari)
      - bot_token: ${TELEGRAM_BOT_TOKEN}  # .env dan bot token
        chat_id: ${TG_DATABASE_WARN_CHAT}  # mavzu guruhi
        message_thread_id: ${TG_DATABASE_WARN_TOPIC}  # forum mavzusi; bo‘sh = umumiy chat
        parse_mode: HTML  # <b>, <i> va <a> teglariga ruxsat
        send_resolved: true  # hal bo‘lganda ✅ ham yuboriladi
        disable_notifications: true  # jim yetkaziladi
        message: '{{ template "telegram.message" . }}'  # matn templates/telegram.tmpl dan yig‘iladi

  - name: logs-critical  # logs mavzusi, critical: baland
    telegram_configs:  # bu receiver’ning Telegram integratsiyasi(lari)
      - bot_token: ${TELEGRAM_BOT_TOKEN}  # .env dan bot token
        chat_id: ${TG_LOGS_CRIT_CHAT}  # mavzu guruhi
        message_thread_id: ${TG_LOGS_CRIT_TOPIC}  # forum mavzusi; bo‘sh = umumiy chat
        parse_mode: HTML  # <b>, <i> va <a> teglariga ruxsat
        send_resolved: true  # hal bo‘lganda ✅ ham yuboriladi
        disable_notifications: false  # ovoz chiqarish
        message: '{{ template "telegram.message" . }}'  # matn templates/telegram.tmpl dan yig‘iladi

  - name: logs-warning  # logs mavzusi, warning: jim
    telegram_configs:  # bu receiver’ning Telegram integratsiyasi(lari)
      - bot_token: ${TELEGRAM_BOT_TOKEN}  # .env dan bot token
        chat_id: ${TG_LOGS_WARN_CHAT}  # mavzu guruhi
        message_thread_id: ${TG_LOGS_WARN_TOPIC}  # forum mavzusi; bo‘sh = umumiy chat
        parse_mode: HTML  # <b>, <i> va <a> teglariga ruxsat
        send_resolved: true  # hal bo‘lganda ✅ ham yuboriladi
        disable_notifications: true  # jim yetkaziladi
        message: '{{ template "telegram.message" . }}'  # matn templates/telegram.tmpl dan yig‘iladi

  - name: sre-critical  # sre mavzusi, critical: baland
    telegram_configs:  # bu receiver’ning Telegram integratsiyasi(lari)
      - bot_token: ${TELEGRAM_BOT_TOKEN}  # .env dan bot token
        chat_id: ${TG_SRE_CRIT_CHAT}  # mavzu guruhi
        message_thread_id: ${TG_SRE_CRIT_TOPIC}  # forum mavzusi; bo‘sh = umumiy chat
        parse_mode: HTML  # <b>, <i> va <a> teglariga ruxsat
        send_resolved: true  # hal bo‘lganda ✅ ham yuboriladi
        disable_notifications: false  # ovoz chiqarish
        message: '{{ template "telegram.message" . }}'  # matn templates/telegram.tmpl dan yig‘iladi

  - name: sre-warning  # sre mavzusi, warning: jim
    telegram_configs:  # bu receiver’ning Telegram integratsiyasi(lari)
      - bot_token: ${TELEGRAM_BOT_TOKEN}  # .env dan bot token
        chat_id: ${TG_SRE_WARN_CHAT}  # mavzu guruhi
        message_thread_id: ${TG_SRE_WARN_TOPIC}  # forum mavzusi; bo‘sh = umumiy chat
        parse_mode: HTML  # <b>, <i> va <a> teglariga ruxsat
        send_resolved: true  # hal bo‘lganda ✅ ham yuboriladi
        disable_notifications: true  # jim yetkaziladi
        message: '{{ template "telegram.message" . }}'  # matn templates/telegram.tmpl dan yig‘iladi

  - name: deploys  # Deploys mavzusi: jim, ✅ davomi yo‘q
    telegram_configs:  # bu receiver’ning Telegram integratsiyasi(lari)
      - bot_token: ${TELEGRAM_BOT_TOKEN}  # .env dan bot token
        chat_id: ${TG_DEPLOYS_WARN_CHAT}  # mavzu guruhi
        message_thread_id: ${TG_DEPLOYS_WARN_TOPIC}  # forum mavzusi; bo‘sh = umumiy chat
        parse_mode: HTML  # <b>, <i> va <a> teglariga ruxsat
        send_resolved: false  # hal qiladigan narsa yo‘q
        disable_notifications: true  # jim yetkaziladi
        message: '{{ template "telegram.message" . }}'  # matn templates/telegram.tmpl dan yig‘iladi

  # Integratsiyasi yo‘q receiver: bu yerga yo‘naltirilgan alertlar qabul qilinadi va tashlab yuboriladi.
  - name: blackhole  # integratsiyasi yo‘q receiver: qabul qiladi va tashlab yuboradi

# Tegishli yuqori priority alert yonayotganda past priority alertlarni bostirish.
# Misol: ma’lumotlar bazasi tushgan (P1), shuning uchun "too many connections" (P2) hech narsa qo‘shmaydi.
inhibit_rules:  # ba’zilar yonayotganda ayrim alertlarni o‘chirish
  - source_matchers: [priority="P1"]  # agar shunday P1 yonayotgan bo‘lsa...
    target_matchers: [priority=~"P2|P3"]  # ...P2 va P3 alertlarni o‘chir...
    # Faqat shu yorliqlar mos kelganda, ya’ni bir xil category, host VA container.
    # "name" bo‘lmasa, bitta cadvisor alerti har bir containerni o‘chirardi; "category" bo‘lmasa,
    # server alerti o‘sha hostdagi database alertini o‘chirardi.
    equal: [category, instance, name]  # ...shu yorliqlar teng bo‘lganda
  - source_matchers: [priority="P2"]  # P2 uchun P3 dan ustunlik xuddi shunday
    target_matchers: [priority="P3"]
    equal: [category, instance, name]
  # Priority’si yo‘q alertlar (custom qoidalar, make test-alert): critical warning’ni o‘chiradi.
  - source_matchers: [severity="critical"]
    target_matchers: [severity="warning", priority=""]
    equal: [category, instance, name]

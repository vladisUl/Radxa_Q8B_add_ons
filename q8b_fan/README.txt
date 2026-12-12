Сборка (из каталога q8b_fan):
    gcc -std=c11 -O2 -Wall -Wextra -Werror q8b-fan.c -lm -o q8b-fan

Ручной запуск:
    ./q8b-fan --run ./q8b-fan.conf

По желанию, подробная запись температур:
    ./q8b-fan --run ./q8b-fan.conf --record

Допустимо также: ./q8b-fan --run --record ./q8b-fan.conf
При --record CSV появляется в /var/log/q8b-fan/q8b-fan-YYYYMMDD-PID.csv.
Старые CSV версия v3 не удаляет.

Калибровка:
    ./q8b-fan --calibrate ./q8b-fan.conf

Управление/инспекция:
    ./q8b-fan --probe
    ./q8b-fan --restore   (только если контроллер не работает)
    tail -n 30 /var/log/q8b-fan/events.log

Для установки в systemd:
    install -m 755 q8b-fan /usr/local/sbin/q8b-fan
    install -m 644 q8b-fan.conf /etc/q8b-fan.conf
    install -m 644 q8b-fan.service /etc/systemd/system/q8b-fan.service
    systemctl daemon-reload
    systemctl start q8b-fan
    journalctl -u q8b-fan -n 30 --no-pager

На SIGINT/SIGTERM контроллер возвращает ADSP auto: pwm1_enable=2.
В режиме --record ошибка записи CSV трактуется как ошибка программы,
без --record зависимость от CSV полностью отсутствует.

Регулирование v3 (штатные настройки)
    Пуск при feedback >= 50 °C. В течение kick_s PWM не ниже pwm_start.
    Остановка по любому из двух независимых условий:
    cold — feedback <= 48.5 °C непрерывно 15 с;
    minimum_pwm — после пуска PWM = pwm_hold и feedback <= 49 °C
    непрерывно 60 с. Отсчёт начинается с команды минимального PWM.
    Пороги задаются отступами off_hysteresis_c и hold_off_margin_c от setpoint_c.
    Успешный reload сбрасывает оба таймера. Защита использует сырые температуры.
    Исключение: pmc8280c-thermal (PMC8280C) — диагностическая зона OTHER.
    Показание может оставаться на уровне пройденного аппаратного термопорога
    (например, 88 °C) и не отражать текущее охлаждение. Зона не участвует
    в программной защите PROTECT и условиях выхода из неё; остальные PMIC
    и VBAT защищены по-прежнему. Зона сохраняется в CSV и выводе sensors,
    но не в --probe (группа OTHER). Термозащита ядра Linux не изменяется.

CSV при --record
    p_term и pwm_unsat — P и P+I до ограничений, только в PI.
    below_since_s и hold_since_s — длительности непрерывного выполнения условий.
    off_reason — причина остановки или текущее условие ожидания.
    При переходе в OFF запись выполняется вне очереди.
    pwm_read показывает значение PWM, не частоту вращения.

При обновлении сохраните местную калибровку перед заменой /etc/q8b-fan.conf.
После установки новой сборки и unit выполните systemctl daemon-reload
и systemctl restart q8b-fan. Старый бинарник не принимает новые ключи.

![SparSIT LAB: програма для Windows, що працює з аналізатором Siglent SHA850A, осцилографом SDS1204X-E, мультиметром UT61D+ і SDR](docs/cover.png)

# SparSIT LAB: лабораторія приладів для Windows

Одна програма для аналізатора, осцилографа, мультиметра й SDR: перевірка антен, кабелів і ВЧ-вузлів з протоколом вимірювань. Програма в бета-версії, доступ безкоштовний.

**[Отримати бета-версію](https://www.sparsit.com.ua/tools/siglent-lab/)** · [Ліцензія](LICENSE.txt) · [Онлайн-інструменти SparSIT](https://www.sparsit.com.ua/tools/)

## Прилади

| Розділ | Прилад | Можливості |
|---|---|---|
| **Спектроаналізатор і ВНА** | Siglent SHA850A | КСХ, резонанс, смуга, імпеданс, S11/S21, сегментний свіп із власним кроком, спектрограма, маска |
| **Осцилограф** | Siglent SDS1204X-E | Екран на ПК, тригери, вимірювання, тест за маскою |
| **Мультиметр** | UNI-T UT61D+ | Запис у CSV, графік, звуковий сигнал виходу за допуск |
| **SDR** | HackRF, ADALM-Pluto | Сканування частот, виявлення сигналів, FPV-відео, ADS-B, DVB-T2 |
| **Інструменти** | BLDC | Розрахунок двигуна та інвертора, налаштування FOC, монітор регулятора через COM-порт |

## Типові задачі

- **Антена:** КСХ, резонанс, смуга та висновок «придатна» чи «ні».
- **Кабель:** втрати, відстань до пошкодження (DTF), довжина за фазою.
- **Фільтр:** S21 з лінією допуску та експортом Touchstone `.s1p` / `.s2p`.
- **Узгодження:** L-, π- і T-ланки з номіналами ряду E24.

Потрібні Windows і .NET 8 Desktop Runtime. Є демо-режим без приладу.

Помилки та побажання пишіть в [Issues](../../issues).

## Пов'язані інструменти

- [Калькулятор радіозв'язку](https://www.sparsit.com.ua/tools/radio-link/)
- [LC-контур](https://www.sparsit.com.ua/tools/lc-resonance/)
- [COM-порт термінал у браузері](https://www.sparsit.com.ua/tools/serial-terminal/)

---

**English.** SparSIT LAB is a Windows workstation for the Siglent SHA850A analyzer/VNA, SDS1204X-E oscilloscope, UNI-T UT61D+ multimeter, HackRF and ADALM-Pluto SDR, plus BLDC tools. It is proprietary software in free beta. [Request access](https://www.sparsit.com.ua/tools/siglent-lab/).

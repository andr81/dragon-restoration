---
title: "Buoyancy и corrector weights"
type: research-note
domain: boat-state
status: done
created: 2026-06-29
updated: 2026-06-29
sources:
  - "[[sources/ida-class-rules-2026]]"
  - "[[sources/ida-class-rules-2020-de-mirror]]"
  - "[[sources/ida-carvel-wood-spar-appendix]]"
tags: [buoyancy, corrector-weights, class-rules, dragon-class]
related:
  - "[[research/class-rules]]"
  - "[[research/architecture-decision]]"
  - "[[boat/dimensions]]"
summary: "Buoyancy 1400 L (НЕ 1700 — это displacement!) обязательно для пост-1991. Для Classic Dragons НЕ обязательно, но рекомендуется. Corrector weights max 20 kg между stations 4-12. Test после 2008: 90° крен + 30 мин на плаву (wooden освобождены)."
---

# Buoyancy и corrector weights

## 1. ⚠️ Важно: 1400 L (НЕ 1700)

**Часто путают:** **1700 кг — это DISPLACEMENT** (минимальный вес лодки в class condition).
**1400 L — это buoyancy** (плавучесть, объём встроенных отсеков/foam) — это разные вещи.

## 2. Правило 2.191 — buoyancy

- **Все Драконы, впервые обмеренные после 01.03.1991, обязаны иметь ≥ 1 400 L встроенной плавучести.**
- **Для Classic Dragons (до-1991, твоя ситуация):** формально **НЕ обязательна** — оригинальные Драконы её не имели.
- При major repair / refit — настоятельно **рекомендуется** добавить, но IDA не требует пересертификации, если лодка по сути остаётся pre-1991.
- На практике Classic Dragons часто ограничиваются ~700-900 L (лучше нуля).

## 3. Варианты реализации buoyancy

| Тип | Pros | Cons |
|-----|------|------|
| **Sealed bulkheads** (носовой + кормовой отсеки) | Permanently, аутентично | Отнимает объём кокпита |
| **Closed-cell PU foam** (Divinycell H60/H80) | Лёгкий, не съедает кокпит, плотность 30-35 kg/m³ | Внутри корпуса под палубой |
| **Inflatable bags** | Дёшево, временно | Не для топовых регат |

**Типичная схема:** носовой отсек (форпик) + кормовой (за кокпитом под палубой) + closed-cell foam под палубой.

**Materials:**
- **Divinycell H80** — 35 EUR/м² за 25 мм toughнесс
- **Airex T90** — альтернатива
- **PU foam от 30 кг/м³** — минимальная плотность

## 4. Test плавучести (после 01.03.2008)

- ⚠️ **Wooden boats освобождены от теста!**
- Hull в racing condition (без парусов) кренится на 90° минимум 1 минуту
- После — должна сама встать и плавать ≥ 30 минут без погружения палубы
- Тест в присутствии IDA officer/measurer
- Builder выдаёт **"Declaration of Buoyancy"** с типом, объёмом, расположением

## 5. Рекомендация для проекта в Минске (Classic, до-1991)

**Идти по пути Classic — не привязываться к 1 400 L:**
- Sealed bulkheads в форпике + под кокпитом
- **Divinycell H80 closed-cell foam** под палубой — 35 EUR/м² за 25 мм
- Если планируется регата с IDA-обмером — спросить у БФПС + IDA technical committee, нужна ли formal Declaration

Достижимо ~700-900 L без серьёзной перепланировки cabin.

## 6. Corrector weights — минимальный вес лодки

### Правила (CR 2021/2024/2026, идентичны)

- **Минимальный вес: 1 700 кг.** Входит:
  - Hull, deck, fittings
  - Мачта, гик, спинакер-гик
  - Штатный standing + running rigging
- **Не входит:** паруса, спасжилеты, якорь, цепь, прочее

### Если фактический вес < 1 700 кг

→ Добавляются **corrector weights**:

- **Максимум 20 кг** суммарно разрешено внутри hull
- **Расположение:**
  - ≤ 20 кг → между stations 4 и 12 (центр, под пайолами или вдоль kilson)
  - **> 20 кг → симметрично СНАРУЖИ stations 4** (в носу/корме симметрично) — фиксируется отдельно
- **Материал:** обычно свинец (lead); иногда чугунные плитки
- **Крепление:** болтами через kilson или к floors, **permanently fixed**
- **Маркировка:** каждый corrector имеет видимый штамп веса для measurer

### Procedure обмера

1. Калиброванные весы (±0.5 кг точность по IDA)
2. Если weight < 1700 кг — расчёт дефицита
3. Изготовление corrector weights, болты в hull
4. Повторное взвешивание + центр тяжести (LCG check)
5. Внесение в measurement certificate с фото

### Практика для wooden Dragon

- **Hardwood carvel hulls обычно сами весят 1750-1900 кг** — corrector нужен редко
- GRP лодки часто 1620-1680 кг → нужен ~20-40 кг
- При **heavy sapele/iroko + bronze fittings** — скорее проблема **превышения**, не недобора

## 7. Связь с расчётом массы (см. [[research/architecture-decision]])

| Методика обшивки | Расчётная масса лодки | Δ до 1700 |
|------------------|----------------------:|----------:|
| Carvel + cotton + полисульфид (A) | 1 565 кг | **−135 кг** (нужен internal lead — но >20 kg, регулируется снаружи stations 4) |
| ⭐ Carvel + epoxy spline G/flex (B) | 1 660 кг | **−40 кг** (внутренний lead под мачтой, ОК) |
| Carvel + glass sheathing (C) | 1 641 кг | −59 кг (на границе 20 кг лимита) |
| Cold-moulded class-min | 1 752 кг | **+52 кг ПЕРЕВЕС** — на обмере не пройдёт! |
| Strip-plank WRC + ткань | 1 ~уравновешено | OK |

**Вариант B оптимален** — даёт минимальный, простой в установке corrector weight.

## Открытые вопросы

- **Точная плотность closed-cell foam в правиле 2.191** — нужен прямой запрос в IDA TC (PDF секцию надо прочитать вручную)
- **Для Classic Dragon до-1991 — нужна ли Declaration of Buoyancy при обмере для регат IDA?** — спросить у БФПС + IDA technical committee
- **Buoyancy compartments 1400 L** — где разместить в восстанавливаемом корпусе Дракона. Носовой отсек до stations 3 + кормовой от stations 13 даёт ~700-800 L; foam под палубой между beams — ещё 200-400 L
- **Точная плотность твоей mahogany-планки** — взвесить образец 100×100×15 мм. Honduras vs African vs Khaya разброс 530-680 kg/m³, меняет расчёт массы ±30 кг
- **Sheathing 6 oz + epoxy подводной части** — добавляет ~30 кг, пересчитать баланс

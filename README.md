# TradingView-strategy-EMA200-Donchian-breakout-ATR-risk
Pine Script trading strategy for TradingView. EMA200 trend filter, Donchian breakout entries, ATR-based risk management.

## Debug Pack v1.0 (dev)

Открыть TradingView → Data Window → строки `DBG ...`.

### 1) Сигналы и попытки
- **DBG rawSig** — сколько баров давали сигнал `longCondition=true`.
- **DBG submitBars** — сколько баров мы реально вызвали `strategy.entry()` (`submitLong=true`).

### 2) Конверсия попыток в сделки
> Важно: `process_orders_on_close=false`, entry отправляется на баре t и исполняется на open бара t+1 (если исполняется).
- **DBG submit->trade** — сколько submit на прошлом баре превратились в сделки на текущем.
- **DBG submit->NO trade** — сколько submit на прошлом баре не дали сделку на текущем.

### 3) Эталон TradingView
- **DBG closedTrades (TV)** — закрытые сделки.
- **DBG openTrades (TV)** — открытые сделки (может быть 0, если на последнем баре нет открытой позиции).
- **DBG totalTrades (TV)** — всего сделок = closed + open.

### 4) Почему не вошли (cash/no-leverage)
- **DBG qtyCalc** — сколько монет стратегия ХОТЕЛА купить по риску: `riskCash / stopDistance`.
- **DBG stopDistance (ATR*K)** — стоп-дистанция; чем меньше стоп, тем больше требуется qty.
- **DBG maxAffordableQty** — максимум монет, которые можно купить без плеча: `equity/close`.
  > Это значение на текущем баре Data Window (последний бар или бар под курсором), не “итог по истории”.
- **DBG qtyTooBigBars** — сколько раз на баре submit было `qtyCalc > maxAffordableQty` (вход физически невозможен без плеча).

**Быстрое правило:**
- если `qtyCalc > maxAffordableQty` ⇒ не вошли из-за недостатка средств (cash model).
- если `qtyCalc <= maxAffordableQty`, но сделки нет ⇒ причина не в средствах (проверять ограничения биржи/минимальный qty/округление/исполнение).

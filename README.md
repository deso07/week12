# Неделя 12 — Swap через Raydium

Vault впервые работает с внешней биржей: меняет свои токены через CLMM-пул Raydium (CPI), с защитой от проскальзывания.

## В devnet

| | |
|---|---|
| Программа vault | [`12FLqpW7…`](https://explorer.solana.com/address/12FLqpW7BPwwfLxVk9zUtnK6gHPzNE17K6xBTGwu3jTF?cluster=devnet) |
| Пул Raydium CLMM | [`55Di1qfn…`](https://explorer.solana.com/address/55Di1qfn7TnqyskgDWLA1P5Hw4jxPEuzRJHA5Jpuxa5b?cluster=devnet) (TOKEN_A [`235PZ1pm…`](https://explorer.solana.com/address/235PZ1pmPQnfGfz8weNuqd8qBbJqQWNB32EgZ4FQY46N?cluster=devnet), TOKEN_B [`9D6H4124…`](https://explorer.solana.com/address/9D6H41241m13jZW6a96t31ToYvpKGdhE7bARVi2LAVNx?cluster=devnet)) |
| VaultState | [`3SjmyRNR…`](https://explorer.solana.com/address/3SjmyRNRwxAy7yGAWrf92a5RUn1fGUJDEmVfjxAcgwZp?cluster=devnet) |
| `add_pair_token` | [tx](https://explorer.solana.com/tx/3Yh39jJgicFRzyzb2FT8TTZUSMLGLAcafv4Rmv7iRoXrFs1XytAKb6GpRocwkuY9S68bUcv5zVZizU9jVBHQ5JYE?cluster=devnet) |
| `deposit` 1 000 A | [tx](https://explorer.solana.com/tx/4QEFtDTbvsAyQgYpFbUYSAeJYTZ1FYKQbo9onTURYLd64R2KyfKTpfEokmFKKSpYBrT69bdRj7kEfv5wNy8fNHQ6?cluster=devnet) |

## Swap

| | |
|---|---|
| ✅ Успешный обмен 300 A → B (минимум = ожидаемое − 1%) | [tx](https://explorer.solana.com/tx/4WWBai2QRz8gexbHpYWZZqtg8yftypV92sxF9UoTiHXo9FVikAv5P8txZC2dVfvxR2vCSo6SkKpuiCqaRmBUpxJp?cluster=devnet) |
| ❌ Отклонённый из-за slippage (минимум = ожидаемое + 5%) | [tx](https://explorer.solana.com/tx/fBjD3MCQBfEMrpq9aV6dnSQLcZu5sdd2Qzg5Lr9Q5UTpUexrnttUuJczD6dsFr57b5nhPDtqChyfsCQ8nNx1ZQ1?cluster=devnet) — Raydium: `TooLittleOutputReceived`, транзакция откатилась целиком |
| Весь B → A + `sync_vault` одной транзакцией | [tx](https://explorer.solana.com/tx/KpHyuoojiwU3ZPenQ5z2uXEaLEuCoyDDfs5M723hmokGxoqGhHw9A3w6JcaFL4W712xVF8raidProomWti4Y2Nt?cluster=devnet) |

**Как изменилась цена.** До обмена 1.000000, после обмена 300 A → B — **0.999720** (−0.028%). Мы продали в пул A, его стало больше, поэтому A подешевел. Сдвиг маленький, потому что около цены много ликвидности (позиция 100 000 / 100 000 в диапазоне 0.9–1.1). Ожидалось 299.208 B, получено 299.208 B: 0.25% — комиссия пула, остальное — price impact.

## Как устроено

- `add_pair_token` — админ один раз задаёт второй токен пары; vault создаёт хранилище B (PDA `["vault_tokens_b", token_mint]`, владелец — PDA vault).
- `swap(amount_in, min_amount_out, a_to_b)` — **CPI в Raydium `swap_v2`**. Платит и подписывает **PDA vault** (`invoke_signed`): токены его, а у PDA нет приватного ключа, поэтому обмен может подписать только программа. Админ лишь даёт команду.
- Вызов Raydium собран вручную в `src/raydium.rs`: 8 байт дискриминатора `sha256("global:swap_v2")[..8]` + аргументы в Borsh, аккаунты в порядке Raydium. Отдельный крейт не нужен.
- **Защита от slippage**: перед обменом скрипт считает ожидаемую сумму через Raydium SDK (`PoolUtils.computeAmountOutFormat`) и передаёт `min_amount_out` на 1% меньше. Если пул отдаст меньше, Raydium откатит всю транзакцию.
- **Проверка пула** (`WrongPool`): владелец аккаунта пула — программа Raydium CLMM, а пара токенов и хранилища пула совпадают с A/B vault. Подсунуть чужой пул нельзя.
- `amount_in = u64::MAX` — обменять весь баланс на момент выполнения (нужно для возврата в A без «пыли»).
- Пока деньги «в рынке», `in_market = true` → `deposit` и `withdraw` возвращают `InMarket`. Когда всё снова в A, `sync_vault` берёт `total_tokens` из реального баланса и снимает паузу. Прибыль или убыток делится между держателями shares автоматически.
- Все действия с пулом — только админ (`Unauthorized`).

## Запуск

```bash
npm install
anchor build && anchor deploy --provider.cluster devnet
# devnet-pool.json — пул из недели 11
ANCHOR_PROVIDER_URL=https://api.devnet.solana.com ANCHOR_WALLET=~/.config/solana/id.json npx tsx scripts/raydium-devnet.ts
npm test     # тесты недель 8–10 на локальном валидаторе
```

Программа больше 400 КБ, поэтому перед обновлением в devnet может понадобиться `solana program extend <PROGRAM_ID> 200000`.

# Hardhat Token Project

## ERC-20 токен на Hardhat + React.


```bash
# Установка
npm install
cd app && npm install && cd ..

# Компиляция
npx hardhat compile

# Запуск локальной сети (отдельный терминал)
npx hardhat node

# Деплой
npx hardhat ignition deploy ignition/modules/TokenDeploy.js --network localhost

# Фронтенд
cd app && npm run dev
```

## MetaMask

| Параметр | Значение |
|----------|----------|
| Network Name | Hardhat Local |
| RPC URL | http://127.0.0.1:8545 |
| Chain ID | 31337 |
| Symbol | HETH |

## Команды

```bash
npx hardhat test     # тесты
npx hardhat compile  # компиляция
```

## Функции

- Выпуск и передача токенов
- Просмотр баланса
- Отправка токенов через MetaMask
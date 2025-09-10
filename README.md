

# ExpenseTracker on Algorand

A decentralized **Expense Tracker dApp** built on the Algorand blockchain using **Algorand TypeScript SDK**.
This project demonstrates how to build, deploy, and interact with a simple smart contract that helps you **track and manage expenses** in a transparent and decentralized way.
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/c82192cb-2987-4e70-ac10-bdad43057838" />

---

## 🚀 What It Does

The **ExpenseTracker smart contract** allows users to:

* Add expenses (with a title & description).
* Store expense details in Algorand’s **global state**.
* Ensure records are secure, transparent, and tamper-proof on the blockchain.

---

## ✨ Features

* 🔗 **Algorand-powered** – Fully decentralized and trustless.
* 📝 **Add Expense** – Add a title and description to keep track of spending.
* 📂 **Global State** – Stores data directly on Algorand blockchain.
* 🛠️ **Beginner-friendly** – Minimal, easy-to-understand smart contract.
* 🌱 **Scalable** – Can be extended with categories, amounts, and timestamps.

---

## 📜 Smart Contract Code

```ts
import { Contract, GlobalState } from '@algorandfoundation/algorand-typescript'

export class ExpenseTracker extends Contract {
  todolist = GlobalState<string>({
    key: "todolist",
    initialValue : " "
  })

  Addtodo(title:string, description:string):string {
    this.todolist.value = title + " " + description;
    return title;
  }
}
```

---

## 🌍 Deployed Smart Contract

🔗 Contract Address: **https://lora.algokit.io/testnet/application/745619057**

---

## 🛠️ How to Run Locally

1. **Clone the repository**

   ```bash
   git clone https://github.com/manovHacksaw/ExpenseTracker-Algorand.git
   cd ExpenseTracker-Algorand
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Compile and deploy** (with Algorand sandbox or your wallet setup)

   ```bash
   npm run build
   npm run deploy
   ```

4. **Interact with contract**

   * Add new expenses
   * Query global state

---

## 🌟 Future Improvements

* Add expense amounts & timestamps
* Filter expenses by categories
* Multi-user support
* Frontend UI integration

---

## 🤝 Contributing

Pull requests are welcome! If you’d like to suggest a feature or fix, feel free to fork the repo and submit a PR.

---

## 📄 License

This project is open-source under the **MIT License**.

---

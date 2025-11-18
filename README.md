
# ClarityVault -Token Vault (Clarity Smart Contract)**

A secure, pausable STX vault contract for storing users’ funds with deposit tracking and safe withdrawal mechanics.

## **Overview**

`token-vault` is a Clarity smart contract that allows users to safely deposit and withdraw STX tokens. It maintains per-user balances, records detailed deposit history, and includes owner-controlled pause functionality to halt all deposits and withdrawals during emergencies.

The contract follows a *checks-effects-interactions* pattern, uses defensive input validation, and keeps complete accounting of total deposits in the vault.

---

## **Features**

### ✔ **Deposit STX**

* Users can deposit any positive amount of STX.
* Deposits automatically update:

  * User balance
  * Total vault deposits
  * Per-user deposit history (including block height timestamp)

### ✔ **Withdraw STX**

* Users can withdraw any portion of their balance.
* Contract uses `as-contract` token transfers and reverts on failure.
* Total deposit count is updated accordingly.

### ✔ **Emergency Pause Controls**

* Only the contract owner can pause/unpause.
* When paused:

  * **No deposits or withdrawals** are allowed.
* Ensures safety during upgrades or unexpected conditions.

### ✔ **Comprehensive Accounting**

* `user-balances` tracks each user’s total STX holdings.
* `deposit-history` logs all deposits individually.
* `deposit-count` provides a running total of user deposits.
* `total-deposits` reflects the entire vault contents.

---

## **Public Functions**

### **`(deposit (amount uint))`**

Deposits STX into the vault.
Validates:

* Contract is not paused
* Amount > 0
  Records deposit and updates balances.

### **`(withdraw (amount uint))`**

Withdraws STX from the vault.
Validates:

* Contract is not paused
* Amount > 0
* User has sufficient balance

### **Owner-only Functions**

#### **`(pause-contract)`**

Pauses deposits and withdrawals.

#### **`(unpause-contract)`**

Re-enables deposits and withdrawals.

---

## **Read-Only Functions**

* **`get-balance`** — Returns user balance
* **`is-paused`** — Returns whether the contract is paused
* **`get-total-deposits`** — Returns total STX stored
* **`get-deposit-history`** — Returns metadata for a specific deposit
* **`get-deposit-count`** — Number of deposits made by a user
* **`is-contract-owner`** — Verifies contract ownership

---

## **Data Structures**

### **Data Vars**

| Name              | Type   | Description       |
| ----------------- | ------ | ----------------- |
| `contract-paused` | `bool` | Global pause flag |
| `total-deposits`  | `uint` | Total STX stored  |

### **Maps**

| Map                  | Key                | Value                             | Purpose                   |
| -------------------- | ------------------ | --------------------------------- | ------------------------- |
| `user-balances`      | principal          | uint                              | Per-user STX balance      |
| `deposit-history`    | {user, deposit-id} | {amount, block-height, timestamp} | Detailed deposit records  |
| `user-deposit-count` | principal          | uint                              | Tracks number of deposits |

---

## **Contract Owner**

The contract owner is set at deployment using:

```
(define-constant contract-owner tx-sender)
```

Only this address can pause/unpause the contract.

---

## **Development Notes**

* Uses **block height as a timestamp proxy** due to Clarity limitations.
* Implements **checks-effects-interactions** to reduce reentrancy-like issues (even though Clarity is non-reentrant by design).
* Follows **defensive assertions** for all user inputs.

---



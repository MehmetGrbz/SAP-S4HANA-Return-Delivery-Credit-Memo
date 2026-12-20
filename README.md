# SAP S/4HANA Return Delivery (`122`) & Vendor Credit Memo (`MIRO`) End-to-End Case Study

![SAP S/4HANA MM](https://img.shields.io/badge/SAP-S%2F4HANA%20MM-0070B8?style=flat-square&logo=sap)
![Process](https://img.shields.io/badge/PROCESS-RETURN%20DELIVERY%20(122)-2E7D32?style=flat-square)
![Finance](https://img.shields.io/badge/FINANCE-CREDIT%20MEMO%20(MIRO)-EF6C00?style=flat-square)

## 1. Executive Summary & Business Scenario

This portfolio project documents an end-to-end **Return Delivery (`Movement Type 122`) & Vendor Credit Memo (`MIRO`)** workflow executed on **SAP S/4HANA (Plant `1010` / Company Code `1010` – Hamburg)**.

The scenario demonstrates how defective goods are handled in a real-world Procure-to-Pay (P2P) environment: **20 PC** of raw material `640` were ordered and received against **PO `4500000197`**. Due to **poor quality (`Reason Code 1`)**, **10 PC** were returned to vendor **`1000008`** via **Return Delivery (`122`)**, while the **10 PC** accepted quantity was invoiced (`FAT-4500000197`) and reversed/credited via a **Vendor Credit Memo (`IADE-4500000197`)**.

---

## 2. End-to-End Process Architecture & T-Code Map

| Phase | Process Step | SAP T-Code / Movement | Key Configuration & Operational Output |
| :--- | :--- | :--- | :--- |
| **1. Ordering** | Standard Purchase Order | `ME23N` | Created **PO `4500000197`** for vendor `1000008` (`20 PC × 100.00 EUR`, Plant `1010`). |
| **2. Receipt** | Goods Receipt | `MIGO` (`101`) | Posted **Material Document `5000000409`** receiving **20 PC** into `1010 / 0001`. |
| **3. Return** | Return Delivery to Vendor | `MIGO` (`122`) | Returned **10 PC** referencing `5000000409` with **Reason for Movement `1` (*Poor quality*)**. |
| **4. Billing** | Incoming Vendor Invoice | `MIRO` (`1 Invoice`) | Posted **`FAT-4500000197`** (**`1,000.00 EUR`** net + `190.00 EUR` `V1` tax = **`1,190.00 EUR`**). |
| **5. Credit** | Vendor Credit Memo | `MIRO` (`2 Credit Memo`) | Posted **`IADE-4500000197`** (**`1,000.00 EUR`** net + `190.00 EUR` `V1` tax = **`1,190.00 EUR`**). |

---

## 3. Key Master Data & Document Trace

| Object / Document | Value / ID | Description |
| :--- | :--- | :--- |
| **Plant / Company Code** | `1010` | Hamburg / Company Code `1010` |
| **Vendor** | `1000008` | ANADOLU CELIK VE METAL SAN. A.S. (`69115 HEIDELBERG`) |
| **Material** | `640` | ST37 SOGUK CESME CELIK MIL (20mm) |
| **Purchase Order (PO)** | `4500000197` | `20 PC` × `100.00 EUR` = `2,000.00 EUR` net |
| **Goods Receipt Doc** | `5000000409` | Movement `101` (`20 PC` → `1010 / 0001`) |
| **Return Delivery** | Movement `122` | `10 PC` returned (*Reason `1`: Poor quality*) |
| **Vendor Invoice** | `FAT-4500000197` | `10 PC` — `1,000.00 EUR` Net + `190.00 EUR` (`V1` 19%) = `1,190.00 EUR` |
| **Credit Memo** | `IADE-4500000197` | `10 PC` — `1,000.00 EUR` Net + `190.00 EUR` (`V1` 19%) = `1,190.00 EUR` |

---

## 4. Step-by-Step Execution & System Proof

### 1. Standard Purchase Order (`ME23N`)
Created Standard PO **`4500000197`** for vendor **`1000008 ANADOLU CELIK VE METAL SAN. A.S.`** covering **20 PC** of Material **`640`** at **`100.00 EUR / PC`**, Delivery Date `14.12.2026`.

![ME23N PO 4500000197](01_ME23N_PO_4500000197.jpg)

### 2. Goods Receipt (`MIGO 101`)
Posted **Material Document `5000000409`** (`Movement Type 101`) receiving **20 PC** of Material **`640`** into Unrestricted-Use stock at **Plant `1010` (Hamburg) / Storage Location `0001`**.

![MIGO GR 101 5000000409](02_MIGO_GR_101_5000000409.jpg)

### 3. Return Delivery to Vendor (`MIGO 122`)
Executed **Return Delivery (`Movement Type 122 - RE return to vendor`)** referencing Material Document **`5000000409`** to return **10 PC** with **Reason for Movement `1` (*Poor quality*)**.

![MIGO Return Delivery 122](03_MIGO_Return_122_10PC.jpg)

### 4. Incoming Vendor Invoice (`MIRO – 1 Invoice`)
Posted incoming vendor invoice **`FAT-4500000197`** for **10 PC** (`1,000.00 EUR` net + `190.00 EUR` `V1` 19% Input Tax = **`1,190.00 EUR`** gross, Balance **`0.00 EUR`**).

![MIRO Invoice FAT-4500000197](04_MIRO_Invoice_FAT_4500000197.jpg)

### 5. Vendor Credit Memo (`MIRO – 2 Credit Memo`)
Posted **Credit Memo `IADE-4500000197`** for the **10 PC** returned quantity (`1,000.00 EUR` net + `190.00 EUR` `V1` 19% Input Tax = **`1,190.00 EUR`** gross, Balance **`0.00 EUR`**).

![MIRO Credit Memo IADE-4500000197](05_MIRO_CreditMemo_IADE_4500000197.jpg)

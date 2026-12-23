# Shop Management System

A console-based shop/store management program written in **C**, built as an early programming project. It runs in the terminal with a simple menu-driven interface and stores data in local files — no database needed.

## Features

- **Register & login** — create an account (first name, last name, username, password) and log in before accessing the system
- **Add Product** — add a product with ID, name, and quantity; the entry date is recorded automatically
- **Display Products** — list all products in a table (ID, name, quantity, date)
- **Update Product** — change a product's name and quantity by ID
- **Delete Product** — remove a product by ID
- **Buy Product** — buy a quantity of a product by ID

## Tech stack

- **Language:** C
- **Storage:** binary file storage (`product.txt` for products, `login12.txt` for login data)
- **IDE project files:** Code::Blocks (`.cbp` / `.layout` included)

## How to run

Compile `main.c` with a C compiler and run the executable, for example:

```bash
gcc main.c -o shop-management
./shop-management
```

> Note: the program uses some Windows/DOS-era functions (`dos.h`, `getch()`, `system("CLS")`), so it builds most smoothly on Windows or in Code::Blocks with MinGW. A prebuilt `main.exe` is also included in the repo.

On first run, register an account, then log in with your username and password to reach the menu:

```
<==Store Management System==>
1. Add Product
2. Display Products
3. Update Product
4. Delete Product
5. Buy Product
0. Exit
```

## Project structure

| File | Purpose |
|---|---|
| `main.c` | Main source code |
| `Shop Management System.c` | Alternate copy of the source |
| `product.txt` | Product data file (created/used at runtime) |
| `login12.txt` | Login data file (created/used at runtime) |
| `Shop Management System.cbp` | Code::Blocks project file |

## Author

**Shabzid Somu** — CSE student at North South University, Bangladesh.

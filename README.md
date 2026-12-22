# Pharmacy POS

A desktop point-of-sale system for a pharmacy, built with Java Swing and MySQL. It was a two-person university project (2023), made with [mabdx](https://github.com/mabdx).

## Features

- Login with two roles: manager and sales assistant
- **Sales:** product search, discounts, and bills saved as PDF and sent to the printer
- **Inventory:** add, update and discontinue products, and manage batches, categories and suppliers
- Stock from expired batches is removed automatically
- Alerts for low stock, with the supplier's contact details
- **Users:** managers can add and delete users and change their roles
- Sales and inventory reports as text files

## Run it

Requires JDK 17 or later and a local MySQL server. The libraries are in `JARs/`.

1. Run `resources/Pharmacy_POS_Script.sql` in MySQL. It creates the database, stored procedures, sample data and two sample logins.
2. Set the `MYSQL_PASSWORD` environment variable to your MySQL password, for example `export MYSQL_PASSWORD='your-password'`. The app connects as `root`; to use another account, change it in `src/Model/DAOs/IDAO.java` and `src/Model/StoredProcedures/LoginAuthenticate.java`.
3. Change `pdfPath` in `src/Controller/ActionListionerController/Admin/Sales/BillChargeButtonListener.java` to a folder on your computer. It is a fixed path, and PDF bills won't save without this.
4. Compile and start the app from the repository root:

```bash
javac -cp "JARs/*" -d out $(find src -name '*.java')
java -cp "out:JARs/*" View.LoginPage
```

On Windows, use `;` instead of `:` in the classpath.

## Structure

- `src/View/`: windows, panels and forms
- `src/Controller/`: listeners, table models and entities
- `src/Model/`: database access through JDBC
- `Javadoc/`: generated documentation

This is a learning project. User passwords are stored as plain text, so don't use it with real data.

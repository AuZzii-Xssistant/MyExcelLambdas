# MyExcelLambdas

A growing collection of reusable Excel **LAMBDA** functions designed to extend Excel with custom formulas that are easy to install, reuse, and maintain.

Each function is documented individually and stored in its own Markdown file, making it easy to browse, search, and track changes using Git.

---

## Features

- Collection of reusable Excel LAMBDA functions
- Individual documentation for every function
- Version controlled with Git and GitHub
- Easy to import into Excel Name Manager or through VBA
- Continuously expanding with new functions and improvements

---

## Repository Structure

```text
MyExcelLambdas/
│
├── Lambdas/
│   ├── UnpivotData.md
│   ├── Bomonth.md
│   └── ...
│
├── VBA/
│   └── ExportLambdas.bas
│
├── README.md
└── LICENSE
```

---

## What's Included?

Each Lambda contains:

- Function name
- Description
- Full Excel formula
- Usage examples (where applicable)

Example:

```excel
=Bomonth(TODAY(),1)
```

Returns the first day of the current month.

---

## Requirements

- Microsoft Excel with LAMBDA support (Microsoft 365 or Excel 2024+)
- Dynamic Array support is recommended.

---

## Installing a Lambda

1. Open Excel.
2. Go to **Formulas → Name Manager**.
3. Select **New**.
4. Enter the function name.
5. Copy the formula from the corresponding Markdown file.
6. Paste it into the **Refers to** field.
7. Save.

The function is now available like any built-in Excel function.

---

## Contributing

Contributions are welcome!

If you have a useful LAMBDA function:

1. Fork this repository.
2. Add a new Markdown file to the `Lambdas` folder.
3. Follow the existing documentation format.
4. Submit a pull request.

Bug fixes, optimizations, documentation improvements, and new functions are all appreciated.

---

## Goals

This project aims to become a community-driven library of high-quality Excel LAMBDA functions that are:

- Well documented
- Easy to understand
- Performance conscious
- Reusable
- Open source

---

## License

This repository is licensed under the MIT License unless otherwise specified.

---

Happy Exceling!

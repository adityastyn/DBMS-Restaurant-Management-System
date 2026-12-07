<p align="center">
  <a href="https://adityastyn-portfolio.vercel.app/#/projects"><img src=".github/assets/banner.svg" alt="Restaurant Management System" width="100%"></a>
</p>

<p align="center">
  <img src=".github/assets/stack.svg" alt="Python · Flask · MySQL · Jinja2 · HTML/CSS" height="36">
</p>

<p align="center">
  <b>Restaurant Management System</b> — Restaurant management web app: reservations, menu, orders and billing. Flask + MySQL (DBMS course project).
  <br><br>
  <a href="https://adityastyn-portfolio.vercel.app"><b>Portfolio</b></a> &nbsp;·&nbsp; <a href="https://github.com/adityastyn"><b>GitHub</b></a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/aditya-satyanarayanan"><b>LinkedIn</b></a>
</p>

---

<!-- body -->
## Overview

A Flask web app backed by **MySQL** for running a small restaurant: table **reservations**, **menu** management, **orders** per table and **billing**. Built for the Database Management Systems course.

## Routes

| Route | What it does |
|---|---|
| `/` | Home |
| `/reservation` | Reserve a table (name, table, time) |
| `/menu` | List, add and delete menu items |
| `/order` | Place an order for a table |
| `/billing` | Generate the bill for a table |

## Run locally

```bash
unzip templates.zip && unzip static.zip
pip install flask mysql-connector-python
python app.py                 # http://127.0.0.1:5000
```

Database helpers (`reserve_table`, `add_menu_item`, `add_order`, `get_orders`, …) live in `db.py`; set your MySQL connection in `db_config` there (database `restaurant_db`).
<!-- /body -->

---

<p align="center">
  <a href="https://adityastyn-portfolio.vercel.app"><img src=".github/assets/footer.svg" alt="Aditya Satyanarayanan · portfolio" width="100%"></a>
</p>

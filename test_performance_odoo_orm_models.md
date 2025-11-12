# Odoo Performance Test: `res.partner` model with 130k+ records

The following button code is used to test the performance of different Odoo ORM methods.  
The main goal is to measure the speed of various ORM methods and compare them with raw SQL queries.  

Standard methods were used to determine the most optimal approach, considering recordset cache (for frequent operations)  
and clearing `env` for operations like QWeb report generation.

## Button Code

```python
import time
import logging

_logger = logging.getLogger(__name__)


def button_test_performance(self):
    partner = self.env['res.partner']
    results = []
    domain = [('customer_rank', '>', 0)]
    fields = ['name', 'email', 'phone', 'city', 'country_id', 'vat', 'comment', 'company_id', 'website', 'mobile']
    all_partners = partner.search([])

    # 1️⃣ Search
    start = time.time()
    res_search = partner.search(domain)
    results.append(f"1️⃣ Search: {len(res_search)}, time: {round(time.time() - start, 4)}s")
    self.env.clear()

    # 2️⃣ Filtered
    start = time.time()
    res_filtered = all_partners.filtered(lambda p: p.customer_rank > 0)
    results.append(f"2️⃣ Filtered: {len(res_filtered)}, time: {round(time.time() - start, 4)}s")
    self.env.clear()

    # 3️⃣ Raw SQL fetch
    start = time.time()
    self.env.cr.execute("SELECT name FROM res_partner WHERE customer_rank > 0")
    raw_records = self.env.cr.fetchall()
    results.append(f"3️⃣ Raw SQL fetch: {len(raw_records)} records, time: {round(time.time() - start, 4)}s")
    self.env.clear()

    # 4️⃣ Search read 10 fields
    start = time.time()
    data_search_read = partner.search_read(domain, fields)
    results.append(f"4️⃣ Search read (10 fields): {len(data_search_read)}, time: {round(time.time() - start, 4)}s")
    self.env.clear()

    # 5️⃣ Search + mapped 10 fields dictionary comprehension
    start = time.time()
    records = partner.search(domain)
    data_mapped = [{
        'id': r.id,
        'name': r.name,
        'email': r.email,
        'phone': r.phone,
        'city': r.city,
        'country_id': r.country_id.id if r.country_id else False,
        'vat': r.vat,
        'comment': r.comment,
        'company_id': r.company_id.id if r.company_id else False,
        'website': r.website,
        'mobile': r.mobile,
    } for r in records]
    results.append(f"5️⃣ Search + mapped (dict, 10 fields): {len(data_mapped)}, time: {round(time.time() - start, 4)}s")
    self.env.clear()

    # 6️⃣ Sorted (ORM method)
    start = time.time()
    sorted_all_partners = all_partners.sorted(lambda p: p.name)
    results.append(f"6️⃣ Sorted: {len(sorted_all_partners)}, time: {round(time.time() - start, 4)}s")
    self.env.clear()

    # 7️⃣ Search + order
    start = time.time()
    res_search_sort = partner.search([], order='name')
    results.append(f"7️⃣ Search found sort: {len(res_search_sort)}, time: {round(time.time() - start, 4)}s")
    self.env.clear()

    # 8️⃣ Raw SQL + ORDER BY name
    start = time.time()
    self.env.cr.execute("""
        SELECT name 
        FROM res_partner 
        ORDER BY name
    """)
    res_sql_sorted = self.env.cr.fetchall()
    results.append(f"8️⃣ Raw SQL sorted fetch: {len(res_sql_sorted)} records, time: {round(time.time() - start, 4)}s")

    # 9️⃣ Search read (with cache)
    start = time.time()
    data_search_read_cached = partner.search_read(domain, fields)
    results.append(
        f"9️⃣ Search read (10 fields, with cache): {len(data_search_read_cached)}, time: {round(time.time() - start, 4)}s")

    # 🔟 Search + mapped (with cache)
    start = time.time()
    records_cached = partner.search(domain)
    data_mapped_cached = [{
        'id': r.id,
        'name': r.name,
        'email': r.email,
        'phone': r.phone,
        'city': r.city,
        'country_id': r.country_id.id if r.country_id else False,
        'vat': r.vat,
        'comment': r.comment,
        'company_id': r.company_id.id if r.company_id else False,
        'website': r.website,
        'mobile': r.mobile,
    } for r in records_cached]
    results.append(
        f"🔟 Search + mapped (10 fields, with cache): {len(data_mapped_cached)}, time: {round(time.time() - start, 4)}s")

    # 🔹 Logs
    for r in results:
        _logger.info(r)
```
Below are the logs from the tests executed immediately after server startup, and repeated logs for comparison:
![img.png](img.png)
Repeated log:
![img_1.png](img_1.png)
Additional log for confirmation:
![img_2.png](img_2.png)

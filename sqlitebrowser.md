

https://stackoverflow.com/questions/5900050/sqlite-table-disk-usage

select name, sum(pgsize)/1000000 as size from dbstat group by name order by size desc limit 30;





https://stackoverflow.com/questions/5900050/sqlite-table-disk-usage

select name, sum(pgsize)/1000000 as size from dbstat group by name order by size desc limit 30;



<img width="295" alt="image" src="https://user-images.githubusercontent.com/96014323/218283395-ec7db51f-8794-4b03-bb2f-6b55bdb8dcd2.png">


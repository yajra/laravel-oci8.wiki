###Oracle Cursor
Example code on how to return a cursor using a procedure.
***Note: Example code below will only work on v2.3++***

```php
/*
  Create the PL/SQL stored function as:

  CREATE OR REPLACE FUNCTION myfunc(p1 IN NUMBER) RETURN SYS_REFCURSOR AS
      rc SYS_REFCURSOR;
  BEGIN
      OPEN rc FOR SELECT city FROM locations WHERE ROWNUM < p1;
      RETURN rc;
  END;
*/

// via Query Builder
return DB::select("SELECT myfunc(5) AS mfrc FROM dual");

// via PDO
$pdo = DB::getPdo();
$stmt = $pdo->prepare("SELECT myfunc(5) AS mfrc FROM dual");
$result = $stmt->execute();
return $stmt->fetchAll(PDO::FETCH_OBJ);
```
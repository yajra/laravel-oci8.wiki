###Oracle Function
Before running the PHP program, create a stored function in SQL*Plus or SQL Developer:

**SQL**
```sql
CREATE OR REPLACE FUNCTION myfunc(p IN NUMBER) RETURN NUMBER AS
BEGIN
    RETURN p * 3;
END;
```

**PHP**
```php
$pdo = DB::getPdo();
$y = 2;

$stmt = $pdo->prepare("begin :y := myfunc(:x); end;");
$stmt->bindParam(':y', $x);
$stmt->bindParam(':x', $y);
$stmt->execute();

return $x; // prints 6
```

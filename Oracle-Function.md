###Oracle Function

```php
    /*
      Before running the PHP program, create a stored function in
      SQL*Plus or SQL Developer:

      CREATE OR REPLACE FUNCTION myfunc(p IN NUMBER) RETURN NUMBER AS
      BEGIN
          RETURN p * 3;
      END;
    */
    DB::transaction(function($conn) {
        $pdo = $conn->getPdo();
        $y = 2;

        $stmt = $pdo->prepare("begin :y := myfunc(:x); end;");
        $stmt->bindParam(':y', $x);
        $stmt->bindParam(':x', $y);
        $stmt->execute();

        dd($x); // prints 6
    });
```
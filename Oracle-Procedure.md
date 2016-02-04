###Oracle Stored Procedure
Before running the PHP program, create a stored procedure in SQL*Plus, SQL Developer or by migration:

**Creating the Procedure with Plain SQL**
```sql
CREATE OR REPLACE PROCEDURE myproc(p1 IN NUMBER, p2 OUT NUMBER) AS
BEGIN
    p2 := p1 * 2;
END;
```

**Creating the Procedure with migrations**
```
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        $command = "
            CREATE OR REPLACE PROCEDURE myproc(p1 IN NUMBER, p2 OUT NUMBER) AS
            BEGIN
                p2 := p1 * 2;
            END;
        ";

        DB::connection()->getPdo()->exec($command);
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        $command = "DROP PROCEDURE myproc";
        DB::connection()->getPdo()->exec($command);
    }
```

**Running the Procedure**
```php
$pdo = DB::getPdo();
$p1 = 8;

$stmt = $pdo->prepare("begin myproc(:p1, :p2); end;");
$stmt->bindParam(':p1', $p1, PDO::PARAM_INT);
$stmt->bindParam(':p2', $p2, PDO::PARAM_INT);
$stmt->execute();

return $p2; // prints 16
```

###Stored Procedure Example based on this article:
http://www.navioo.com/php/tutorials/Array_Binding_and_PLSQL_Bulk_Processing_863.html
```php
    $a = array('abc', 'def', 'ghi', 'jkl');
    $pdo = DB::getPdo();
    $stmt = $pdo->prepare("begin mypkg.myinsproc(:p1); end;");
    $stmt->bindParam(':p1', $a, PDO::PARAM_STR, count($a));
    $stmt->execute();

    $numelems = 20;
    $r = [];
    $stmt = $pdo->prepare("begin mypkg.myselproc(:p1, :n); end;");
    $stmt->bindParam(':p1', $r, PDO::PARAM_STR, $numelems);
    $stmt->bindParam(':n', $numelems);
    $stmt->execute();
    var_dump($r); // print the array
```